Write-Host "=== 1. CURRENT TIME ZONE & LOCATION SERVICE STATUS ===" -ForegroundColor Cyan
$tz = Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\TimeZoneInformation"
$autoTz = Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\tzautoupdate"
[PSCustomObject]@{
    CurrentTimeZone   = $tz.TimeZoneKeyName
    DynamicDSTDisabled = $tz.DynamicDaylightTimeDisabled
    AutoTzStartMode   = $autoTz.Start # 3 = Manual/Triggered, 4 = Disabled
} | Format-List

Write-Host "=== 2. RECENT SYSTEM TIME/ZONE CHANGES (Event ID 1) ===" -ForegroundColor Cyan
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Kernel-General'; ID=1} -MaxEvents 10 -ErrorAction SilentlyContinue |
Select-Object TimeCreated, @{Name='Reason';Expression={
    switch ($_.Properties[2].Value) {
        1 { "System Time Changed" }
        2 { "Time Zone Changed" }
        3 { "System Time & Zone Changed" }
        default { $_.Properties[2].Value }
    }
}}, @{Name='OldTime';Expression={$_.Properties[1].Value}}, @{Name='NewTime';Expression={$_.Properties[0].Value}} | Format-Table -AutoSize

Write-Host "=== 3. CURRENT CONNECTED WI-FI BSSID ===" -ForegroundColor Cyan
$wlanInterface = netsh wlan show interfaces
$wlanInterface | Select-String -Pattern "SSID|BSSID|Signal|Channel|Radio type"

Write-Host "`n=== 4. ALL NEARBY VISIBLE WI-FI BSSIDs (Location Scan Pool) ===" -ForegroundColor Cyan
$wlanNetworks = netsh wlan show networks mode=bssid
$wlanNetworks | Select-String -Pattern "SSID|BSSID|Signal"

Write-Host "`n=== 5. RECENT WI-FI ROAMING EVENTS (Match Timestamp with Section 2) ===" -ForegroundColor Cyan
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-WLAN-AutoConfig/Operational'; ID=8001,11001} -MaxEvents 10 -ErrorAction SilentlyContinue |
Select-Object TimeCreated, Id, @{Name='SSID';Expression={$_.Properties[1].Value}}, @{Name='BSSID';Expression={$_.Properties[3].Value}} | Format-Table -AutoSize



#############################



Add-Type -AssemblyName System.Device
$watcher = New-Object System.Device.Location.GeoCoordinateWatcher
$watcher.Start()
Start-Sleep -Seconds 3
$watcher.Position.Location | Select-Object Latitude, Longitude, HorizontalAccuracy
$watcher.Stop()

#############################

$tz = (Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\TimeZoneInformation").TimeZoneKeyName

$tzEvent = Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Kernel-General'; ID=1} -MaxEvents 20 -ErrorAction SilentlyContinue |
    Where-Object { $_.Properties[2].Value -in @(2,3) } | Select-Object -First 1
$eventTime = if ($tzEvent) { $tzEvent.TimeCreated.ToString("yyyy-MM-dd HH:mm:ss") } else { "None" }

$wlan = netsh wlan show interfaces
$currSSID = ($wlan | Select-String "^\s*SSID\s*:").ToString().Split(":")[1].Trim()
$currBSSID = ($wlan | Select-String "^\s*BSSID\s*:").ToString().Split(":",2)[1].Trim()

$nearbyBSSIDs = (netsh wlan show networks mode=bssid | Select-String "BSSID \d+\s+:" | ForEach-Object { $_.ToString().Split(":",2)[1].Trim() }) -join ", "

$roamEvent = Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-WLAN-AutoConfig/Operational'; ID=8001,11001} -MaxEvents 5 -ErrorAction SilentlyContinue | Select-Object -First 1
$roamInfo = if ($roamEvent) { "$($roamEvent.TimeCreated.ToString('yyyy-MM-dd HH:mm:ss')) ($($roamEvent.Properties[3].Value))" } else { "None" }

Write-Output "TZ: $tz | LastTZShift: $eventTime | CurrSSID: $currSSID ($currBSSID) | LastRoam: $roamInfo | NearbyBSSIDs: [$nearbyBSSIDs]"
exit 0
