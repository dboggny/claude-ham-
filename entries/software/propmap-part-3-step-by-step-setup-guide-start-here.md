---
title: 'PropMap part 3: step-by-step setup guide (start here)'
category: software
author: KD2RCQ
tags: [propagation, WSJT-X, AutoHotkey, setup guide, beginner, PowerShell, FT8, WSPR,
  CW]
bands: [160m, 80m, 60m, 40m, 30m, 20m, 17m, 15m, 12m, 10m, 6m]
modes: [FT8, WSPR, CW]
created: '2026-12-01'
---

## Summary
Beginner-level, copy-and-paste guide to get PropMap (the FT8/WSPR to CW propagation map) running on Windows. Covers installing AutoHotkey v2, a setup script that downloads the helper files and builds the map files, setting your grid, pointing WSJT-X at PropMap, and fixing common problems.

## Details
This guide gets PropMap running on your Windows PC. You do not need to know programming. Everything is copy and paste. Allow about 20 minutes and an internet connection (needed for setup only).

Part 1 has the PropMap.ahk code and the research behind the colors. Part 2 has the propmap.html code. This guide uses both. The setup notes in part 1 about converting the map files yourself are replaced by the script in this guide.

BEFORE YOU START
- Windows 10 or 11.
- WSJT-X installed and decoding FT8 or WSPR.

STEP 1. INSTALL AUTOHOTKEY V2
1. Go to https://www.autohotkey.com/
2. Click Download and pick version 2 (not 1.1).
3. Run the installer and accept the default option.

STEP 2. MAKE THE FOLDER
1. Open File Explorer and go to the C: drive.
2. Right-click an empty spot, choose New, then Folder.
3. Name it PropMap (so the path is C:\PropMap).
Use C:\PropMap and not your Desktop or Documents. Those can be inside OneDrive, which can cause trouble.

STEP 3. TURN ON FILE EXTENSIONS (ONE TIME)
In File Explorer click View, then Show, then File name extensions so there is a check mark. This lets you see if a file got a wrong ending like .txt.

HOW TO SAVE A FILE FROM NOTEPAD (USED IN STEPS 4 AND 6)
1. Open Notepad and paste the text.
2. Click File, then Save As.
3. Next to "Save as type" choose All files (*.*). If you skip this, Notepad adds .txt to the name and nothing will work.
4. Type the exact file name including its ending.
5. Next to Encoding choose UTF-8.
6. Click Save.

STEP 4. SAVE THE SETUP SCRIPT
Save the text in the box at the bottom of this guide as Setup-PropMap.ps1 in C:\PropMap.

STEP 5. RUN THE SETUP SCRIPT
1. Open C:\PropMap in File Explorer.
2. Click the address bar at the top (where it shows C:\PropMap), type powershell and press Enter. A blue window opens.
3. Paste this line into the blue window (right-click pastes) and press Enter:
   powershell -ExecutionPolicy Bypass -File .\Setup-PropMap.ps1
4. Wait about a minute until it prints Finished.
5. Check the list above Finished. All six lines should start with OK. Nothing should say MISSING or WARNING.
The script downloads the helper files and builds the two map files. It creates the folders map and lib inside C:\PropMap for you. The line in step 3 only lets this one script run. It does not change any Windows setting.

STEP 6. SAVE THE TWO PROGRAM FILES
1. Save the code from part 1 (the block after the line "--- PropMap.ahk ---") as PropMap.ahk in C:\PropMap.
2. Save the code from part 2 (the block after "--- map\propmap.html ---") as propmap.html in C:\PropMap\map. Use the same Save As steps as above. Only copy the code itself, not the three backtick lines around it.

STEP 7. SET YOUR GRID
1. In File Explorer go to C:\PropMap\map, right-click propmap.html, choose Open with, then Notepad.
2. Find this line near the top: const HOME_GRID = "AA00AA";
3. Replace AA00AA with your own grid, and keep the quotation marks. Your grid is in WSJT-X under File, Settings, General, My Grid.
4. Click File, then Save.

STEP 8. POINT WSJT-X AT PROPMAP
1. In WSJT-X click File, then Settings, then the Reporting tab.
2. In the UDP Server group set the address to 127.0.0.1 and the port number to 2237.
3. Click OK.

STEP 9. RUN IT
1. In WSJT-X choose FT8 or WSPR mode and pick a band so it is decoding.
2. In File Explorer double-click C:\PropMap\PropMap.ahk.
3. A window called FT8 to CW Map opens. The status line at the top right first says it is waiting for WSJT-X.
4. Within a minute or two lines should appear. Only CQ messages that include a grid are plotted, so be patient on a quiet band.
5. To stop, close the PropMap window.

WHAT THE COLORS MEAN
Green means solid copy, yellow means marginal, red means not copyable. The full explanation and the research behind the cutoffs are in part 1.

IF SOMETHING GOES WRONG
- Double-clicking does nothing, or you get an error about AutoHotkey version 2: install v2 (step 1).
- The file is really named PropMap.ahk.txt or propmap.html.txt: it was saved with the wrong type. Save it again as described above and delete the .txt one.
- The window opens but the map is blank: Setup-PropMap.ps1 did not finish. Run step 5 again.
- A message about WebView2: your PC lacks the Microsoft WebView2 Runtime. It comes with Windows 11 and most Windows 10 PCs. If yours lacks it, install the Evergreen runtime from https://developer.microsoft.com/en-us/microsoft-edge/webview2
- A message "Could not listen on UDP 127.0.0.1:2237": another program is using that port, such as GridTracker, JTAlert or a second copy of PropMap. Close it and start PropMap again.
- The status line stays on waiting for WSJT-X: check that WSJT-X is running and that step 8 is set exactly. Then click OK in the WSJT-X settings again.
- The status line says not FT8 or WSPR: change the WSJT-X mode to FT8 or WSPR.
- The setup script shows red download errors: check your internet connection and run step 5 again.
- The setup script says running scripts is disabled: use the exact line in step 5, including -ExecutionPolicy Bypass.

WHERE THE DOWNLOADED FILES COME FROM
- WebView2.ahk, Promise.ahk, ComVar.ahk and WebView2Loader.dll: https://github.com/thqby/ahk2_lib (MIT license)
- Map outlines: https://github.com/martynafford/natural-earth-geojson, 50m folder (Natural Earth data, CC0)
After setup you can delete the two files ending in .json in C:\PropMap\map. PropMap does not use them.

--- Setup-PropMap.ps1 ---
```powershell
# Setup-PropMap.ps1
# Downloads PropMap's helper files and builds map\countries.js and map\us_states.js.
$ErrorActionPreference = 'Stop'
$ProgressPreference = 'SilentlyContinue'
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

$root = $PSScriptRoot
if (-not $root) { $root = (Get-Location).Path }

New-Item -ItemType Directory -Force -Path "$root\map", "$root\lib\WebView2\64bit" | Out-Null

$ahk = 'https://raw.githubusercontent.com/thqby/ahk2_lib/master'
$ne  = 'https://raw.githubusercontent.com/martynafford/natural-earth-geojson/master/50m/cultural'

$downloads = @(
    @("$ahk/WebView2/WebView2.ahk",              "$root\lib\WebView2\WebView2.ahk"),
    @("$ahk/WebView2/64bit/WebView2Loader.dll",  "$root\lib\WebView2\64bit\WebView2Loader.dll"),
    @("$ahk/Promise.ahk",                        "$root\lib\Promise.ahk"),
    @("$ahk/ComVar.ahk",                         "$root\lib\ComVar.ahk"),
    @("$ne/ne_50m_admin_0_countries.json",       "$root\map\ne_50m_admin_0_countries.json"),
    @("$ne/ne_50m_admin_1_states_provinces.json", "$root\map\ne_50m_admin_1_states_provinces.json")
)
foreach ($d in $downloads) {
    Write-Host ("Downloading " + (Split-Path $d[1] -Leaf) + " ...")
    Invoke-WebRequest -Uri $d[0] -OutFile $d[1] -UseBasicParsing
}

$utf8 = New-Object System.Text.UTF8Encoding($false)

# countries.js = the countries file with a prefix and a suffix
$countries = [System.IO.File]::ReadAllText("$root\map\ne_50m_admin_0_countries.json", $utf8)
[System.IO.File]::WriteAllText("$root\map\countries.js", ("window.COUNTRIES=" + $countries + ";"), $utf8)

# us_states.js = only the lines (one per state) that belong to the United States
$lines = [System.IO.File]::ReadAllLines("$root\map\ne_50m_admin_1_states_provinces.json", $utf8)
$us = @()
foreach ($line in $lines) {
    if ($line.Contains('"admin": "United States of America"')) {
        $us += $line.TrimEnd().TrimEnd(',')
    }
}
if ($us.Count -ne 51) {
    Write-Host ("WARNING: expected 51 US states, found " + $us.Count) -ForegroundColor Yellow
}
$statesJs = 'window.US_STATES={"type":"FeatureCollection","features":[' + ($us -join ',') + ']};'
[System.IO.File]::WriteAllText("$root\map\us_states.js", $statesJs, $utf8)

Write-Host ""
$expected = @('map\countries.js', 'map\us_states.js', 'lib\WebView2\WebView2.ahk',
              'lib\WebView2\64bit\WebView2Loader.dll', 'lib\Promise.ahk', 'lib\ComVar.ahk')
foreach ($f in $expected) {
    if (Test-Path "$root\$f") { Write-Host "OK      $f" }
    else { Write-Host "MISSING $f" -ForegroundColor Red }
}
Write-Host ""
Write-Host "Finished."
```

## Sources
Companion entries: PropMap part 1 and part 2 | AutoHotkey v2: https://www.autohotkey.com/ | WebView2 library for AHK v2 (MIT): https://github.com/thqby/ahk2_lib | Natural Earth GeoJSON (CC0): https://github.com/martynafford/natural-earth-geojson | Microsoft WebView2 Runtime: https://developer.microsoft.com/en-us/microsoft-edge/webview2
