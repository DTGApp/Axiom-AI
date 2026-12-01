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
