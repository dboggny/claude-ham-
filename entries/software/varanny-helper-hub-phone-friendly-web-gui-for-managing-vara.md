---
title: 'Varanny Helper Hub: phone-friendly web GUI for managing VARA modems'
category: software
author: KD2RCQ
tags: [varanny, vara, powershell, hamlib, rigctld, windows, field, grid-down, iphone]
bands: [HF, VHF, UHF]
modes: [VARA HF, VARA FM]
created: '2026-12-01'
---

## Summary
A PowerShell 7 web page that starts and stops varanny.exe and edits varanny.json through a form, so you never touch raw JSON. It runs on a plain TCP listener (no http.sys, urlacl or admin needed for daily use) and works from a phone on your LAN or on a local hotspot with no internet.

## Details
# Varanny Helper Hub

Full source (VarannyHelperHub.ps1, Setup.ps1, both .bat files, CHEAT-SHEET.txt): https://github.com/dboggny/VarannyHelperHub

A local web GUI that starts/stops varanny.exe and lets you edit varanny.json via a form (no JSON brackets, no editor).

Reachable at:
- http://localhost:5000 (on the host machine)
- http://<host-ip>:5000 (from phone or other devices)

The server uses a raw TCP listener, NOT Windows' http.sys service. That means no urlacl reservations, no admin to run, and no "netsh http" debugging.

## How it works

- VarannyHelperHub.ps1 is one PowerShell 7 script: a TcpListener on port 5000 that serves a status page and an edit form, and reads and writes varanny.json.
- Add and Delete modem are in memory only. Nothing is written until you click Save, and Save refuses incomplete modems, so a half-finished edit can't break a headless setup.
- The CatCtrl (rigctld) block is omitted from the saved JSON when CAT Cmd is blank.
- Several modems may share a port (VARA FM 8300, VARA HF 8400) because only one runs at a time.
- Gotcha it avoids: in PowerShell, a hashtable with a key literally named "count" shadows .Count, so the form field is named modem_count and sizes use .Keys.Count.

## Files (all live in C:\VarannyHelperHub)

- VarannyHelperHub.ps1: the web server / GUI / JSON editor
- LaunchVarannyHelperHub.bat: daily launcher (no UAC)
- Setup.ps1: one-time permissions setup
- RunSetup.bat: launcher for Setup (triggers UAC)
- CHEAT-SHEET.txt: usage notes

## Initial install (do once per machine)

1. Install PowerShell 7 from the Microsoft Store (search "PowerShell", the blue icon app by Microsoft).
2. Create folder C:\VarannyHelperHub
3. Copy all the files into that folder.
4. Unblock the files. In any PowerShell window run: Get-ChildItem C:\VarannyHelperHub\* | Unblock-File. Alternative: right-click each file, Properties, check "Unblock", OK.
5. Double-click RunSetup.bat, click YES on the UAC prompt, wait for "Setup complete." Setup only grants your user Modify on varanny.json (so the GUI can save without admin) and adds a Windows Firewall rule for inbound TCP 5000 on all three profiles. It does NOT touch http.sys, urlacl, the registry or any system service. Run it once.
6. Double-click LaunchVarannyHelperHub.bat and open http://localhost:5000

## Daily use

- Start: double-click LaunchVarannyHelperHub.bat (no UAC, no prompts).
- Stop the hub: close the PowerShell window. The port is released cleanly.
- Start/stop varanny itself with the buttons in the web UI.

## Editing varanny.json

1. Click "Stop varanny" if it's running (editing is blocked while it runs)
2. Click "Edit varanny.json"
3. Change values, click "+ Add Modem", or click "Delete this modem"
4. Click "Save Changes"
5. Click "Start varanny"

Per-modem fields:
- Name: free-form label (must be unique)
- Type: "fm" for VARA FM, "hf" for VARA HF (lowercase)
- Cmd: full path to VARAFM.exe or VARA.exe
- Config: full path to the per-modem .ini file
- Port: VARA TCP port (8300 for FM, 8400 for HF default)

CAT / Rig Control (optional, per-modem):
- CAT Port: Hamlib rigctld listening port (default 4532)
- Dialect: almost always "hamlib"
- CAT Cmd: full path to rigctld.exe (leave blank to disable CAT for that modem)
- CAT Args: Hamlib args, e.g. "-m 3071 -r COM5 -s 19200 -t 4532"

Type single backslashes in paths; the script handles the JSON escaping. VARA's own internal CAT must be disabled when rigctld owns the COM port.

## Backups

Before any manual edit, copy varanny.json to varanny.json.bak. The GUI does not auto-backup. Worth backing up: C:\VarannyHelperHub, C:\Program Files\varanny-windows-amd64 (varanny and its json), your VARA and VARA FM .ini files, and your VARAC config folders.

## Headless / autostart (Task Scheduler)

1. Run RunSetup.bat once while you have a screen and keyboard.
2. Win + R, taskschd.msc, then "Create Task..." (not Basic Task).
3. General: name "Varanny Helper Hub", "Run whether user is logged on or not". Highest privileges is not needed.
4. Triggers: New, "At startup".
5. Actions: New, Start a program. Program: pwsh. Arguments: -ExecutionPolicy Bypass -File "C:\VarannyHelperHub\VarannyHelperHub.ps1". Start in: C:\VarannyHelperHub.
6. Settings: uncheck "Stop the task if it runs longer than 3 days".
7. OK, enter your Windows password once. Right-click the task, Run, to start it without rebooting.

The script runs with no window. To stop it, End the task in Task Scheduler.

## Field use without internet

Use a local WiFi access point on the laptop, and join the phone to it. The ITLEC "WiFi Hotspot (Access Point)" Microsoft Store app works offline, and the built-in Windows Mobile Hotspot is a free alternative. Auto-start of the AP can conflict with home WiFi on a single adapter, so launch it manually when going to the field. Bluetooth PAN will not work without cellular service, because an iPhone's Personal Hotspot needs it to enable.

Use the Network line the script prints at startup (the laptop's IP on the AP interface) in the phone's browser. The firewall rule from Setup covers Domain, Private and Public profiles, so changing networks does not break access.

## Troubleshooting

- Red "Request error: Unable to read data from the transport connection": harmless. Browsers, especially iOS Safari, open speculative connections they never use; the listener times out after 15 s. Real requests appear as "HH:MM:SS GET /path" in gray.
- Phone can't reach it: watch the PowerShell window. If "GET /" appears, the request reached the server. If nothing appears, it was blocked first. Check the phone is on the same network, use http://<laptop-ip>:5000 (not localhost), and type "http://" explicitly on iOS.
- SmartScreen warns about a .bat file: normal for unsigned scripts, click Run.
- "No modems" shown: varanny.json is missing or has no top-level "Modems" array. Expected shape: { "Port": 8273, "Modems": [ {...}, {...} ] }
- "Access is denied" on save: run RunSetup.bat.
- Port 5000 in use: change $Script:Port in VarannyHelperHub.ps1 and re-run Setup.ps1 so the firewall rule matches.

## LaunchVarannyHelperHub.bat

```
@echo off
title Varanny Helper Hub
cd /d "%~dp0"
pwsh.exe -NoProfile -ExecutionPolicy Bypass -File "%~dp0VarannyHelperHub.ps1"
```

## RunSetup.bat

```
@echo off
cd /d "%~dp0"
powershell.exe -NoProfile -Command "Start-Process pwsh.exe -ArgumentList '-NoProfile -ExecutionPolicy Bypass -File \"%~dp0Setup.ps1\"' -Verb RunAs"
```

## Setup.ps1

```powershell
#Requires -Version 7.0
#Requires -RunAsAdministrator
# One-time setup: (1) grant the current user Modify on varanny.json,
# (2) add a firewall rule for inbound TCP 5000. Safe to re-run.

$VarannyJson = 'C:\Program Files\varanny-windows-amd64\varanny.json'
$Port = 5000
$FirewallRuleName = 'Varanny Helper Hub'

# 1. Grant Modify on varanny.json
if (-not (Test-Path -LiteralPath $VarannyJson)) {
    Write-Host "WARNING: $VarannyJson not found. Install varanny first, then re-run." -ForegroundColor Yellow
} else {
    $user = "$env:USERDOMAIN\$env:USERNAME"
    & icacls $VarannyJson /grant "${user}:(M)" | Out-Null
    if ($LASTEXITCODE -eq 0) { Write-Host 'OK' -ForegroundColor Green }
    else { Write-Host "icacls returned exit code $LASTEXITCODE" -ForegroundColor Red }
}

# 2. Firewall rule for inbound TCP 5000, all profiles
$existing = Get-NetFirewallRule -DisplayName $FirewallRuleName -ErrorAction SilentlyContinue
if ($existing) { Remove-NetFirewallRule -DisplayName $FirewallRuleName -ErrorAction SilentlyContinue }
New-NetFirewallRule -DisplayName $FirewallRuleName -Direction Inbound -Action Allow `
    -Protocol TCP -LocalPort $Port -Profile Any -Description 'Varanny Helper Hub web UI' | Out-Null
Write-Host 'Setup complete.' -ForegroundColor Green
```

## Sources
Full source and cheat sheet: https://github.com/dboggny/VarannyHelperHub . Written by the author with Claude. Tested on Windows 11 with PowerShell 7 and iPhone Safari over local WiFi.
