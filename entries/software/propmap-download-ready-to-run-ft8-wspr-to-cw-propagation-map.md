---
title: 'PropMap download: ready-to-run FT8/WSPR to CW propagation map (GitHub)'
category: software
author: KD2RCQ
tags: [propagation, WSJT-X, AutoHotkey, map, download]
bands: []
modes: [FT8, WSPR, CW]
created: '2026-12-29'
---

## Summary
One ZIP download of PropMap for Windows. Listens to WSJT-X and draws green, yellow or red lines showing whether CW from an area should be copyable by ear.

## Details
Get it at https://github.com/dboggny/PropMap. Click Code, then Download ZIP, and extract it to C:\PropMap. The program, map files and WebView2 library are included, so the copy-and-paste steps and setup script in part 3 are not needed. You need Windows 10 or 11, AutoHotkey v2 and WSJT-X. Set your grid in map\propmap.html, set the WSJT-X UDP Server to 127.0.0.1 port 2237, then run PropMap.ahk. It only listens and never transmits. Full steps are in the README. The research behind the color cutoffs is in PropMap part 1.

## Sources
https://github.com/dboggny/PropMap
