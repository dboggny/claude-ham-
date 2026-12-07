---
title: 'PropMap part 1: FT8/WSPR to CW propagation map, setup and AHK program'
category: software
author: KD2RCQ
tags: [propagation, WSJT-X, AutoHotkey, WebView2, map, UDP, FT8, WSPR, CW]
bands: [160m, 80m, 60m, 40m, 30m, 20m, 17m, 15m, 12m, 10m, 6m]
modes: [FT8, WSPR, CW]
created: '2026-12-01'
---

## Summary
Listen-only AutoHotkey v2 program that reads WSJT-X UDP decodes (FT8 or WSPR) and draws a green, yellow or red line from each sender to your grid, showing whether CW from that area should be copyable by ear. Receive only, sends nothing to WSJT-X or the radio. Part 1 has setup, how the cutoffs were chosen, and PropMap.ahk. The map page is in the companion entry PropMap part 2.

## Details
WHAT IT DOES
PropMap listens to WSJT-X FT8 and WSPR decodes and draws a line from each sender to your home grid on a plain white map with black outlines (US states, countries elsewhere). The line color says whether CW from that area should be readable by ear. It only listens. It sends nothing to WSJT-X or to any radio. Use it as a quick receive-only propagation check, then close WSJT-X and go back to CW.

This is part 1 of 2. Part 1 has setup, the research behind the color cutoffs, and PropMap.ahk (the UDP listener and window). Part 2 has map\propmap.html (the map page, colors and settings). Both files are needed.

REQUIREMENTS
- Windows, AutoHotkey v2
- WSJT-X with UDP Server enabled (Settings > Reporting > UDP Server, address 127.0.0.1, port 2237)
- WebView2 library for AHK v2 (thqby/ahk2_lib, WebView2.ahk and 64bit\WebView2Loader.dll) placed in lib\WebView2\
- Map data, saved as local JS files so no internet is needed. Natural Earth is public domain. Convert the GeoJSON to map\countries.js (window.COUNTRIES = {...}) and map\us_states.js (window.US_STATES = {...}). Countries at 1:50m and admin-1 states at 1:50m are enough. Source: https://github.com/martynafford/natural-earth-geojson

FOLDER LAYOUT
PropMap.ahk
map\propmap.html
map\countries.js
map\us_states.js
lib\WebView2\WebView2.ahk
lib\WebView2\64bit\WebView2Loader.dll

HOW TO RUN
1. Start WSJT-X in FT8 or WSPR mode with the UDP server pointed at 127.0.0.1 port 2237.
2. Run PropMap.ahk.
WSJT-X runs one mode at a time, so you get FT8 or WSPR, whichever it is set to. Only one program can hold UDP port 2237 as set up, so GridTracker or JTAlert cannot share it.

CONTROLS
- Band picker: Live follows the WSJT-X band. Pick any other band heard this session to see its map while its spots are still current.
- Lines box: how many lines to show. Keeps the most recent senders.
- Color checkboxes: turn green, yellow or red lines on or off.
- Mouse wheel zooms, drag pans, double-click resets the view.
- The Lines box and checkboxes are remembered between runs.
- Side list shows call, grid, median dB, number of reports (n) and minutes since last heard.
- Status line shows the band being viewed, its sender count, and the WSJT-X band and mode. It warns if WSJT-X is not in FT8 or WSPR or has gone quiet.

COLORS AND HOW THE CUTOFFS WERE CHOSEN
Green: -6 dB or better, solid copy. Yellow: -7 to -17 dB, marginal. Red: -18 dB or worse, not copyable. Each color uses the median SNR for that callsign on that band, so one strong spot cannot decide it.

Research behind the numbers:
- FT8, WSPR and CW SNR are all quoted in a 2500 Hz reference bandwidth, so they compare directly with no bandwidth correction.
- PA3FWM lists -18 dB for CW copied by ear (W2RS ZRO test) in 2500 Hz. That is the red cutoff, because below it CW is not copyable.
- K0NR gives -12 dB for CW by ear, also in 2500 Hz, and describes it as probably conservative for a highly skilled operator.
- Green is set at -6 dB, 6 dB above K0NR's -12 dB figure. That margin is a judgment call, not a sourced number. It allows for fading, QRM and operator skill, which can shift results by 3 to 6 dB.
- PA3FWM puts WSPR at -29 dB, about 11 dB below the CW figure. He warns the values are approximate and there is no sharp working threshold. The WSJT-X 2.6.0 guide lists FT8 at -21 dB and WSPR at -31 dB for 50 percent decode.
- The SNR is measured at your own receiver, so it already includes your local noise floor.
- Calibrate later: when you copy a real CW station, note the median for that band and area, then shift the cutoffs.

Averaging windows are a starting guess: FT8 reports count for 15 minutes, WSPR reports count for 30 minutes because WSPR only reports every 2 minutes. Every band ages out on its own clock, even after you change bands or close WSJT-X. Nothing is saved when PropMap closes.

LIMITS
- The map shows the path to an area is good. It does not promise a given CW station is loud, since its power and antenna may differ from the FT8 or WSPR station.
- Only FT8 messages with a grid are plotted (mostly CQs and grid replies).
- WSPR spots with no grid or a hashed callsign are skipped.
- On a crowded band WSJT-X may read SNR a little low, which errs on the safe side.
- Sources vary on the WSPR threshold (-28, -29 or -31 dB). It does not affect the colors.

CHANGING SETTINGS
Open map\propmap.html (part 2) in a text editor. At the top of the script section set HOME_GRID to your grid, GREEN_AT, RED_AT, FT8_WINDOW_MIN and WSPR_WINDOW_MIN. The color checkbox labels update to match.

--- PropMap.ahk ---
```autohotkey
#Requires AutoHotkey v2.0
#SingleInstance Force
#Include lib\WebView2\WebView2.ahk

; ============================================================
; PropMap.ahk  -  FT8 to CW propagation map (listen only)
; Listens for WSJT-X UDP messages on 127.0.0.1:2237 and shows
; FT8 and WSPR senders on a map, colored by whether CW should be readable.
; Sends nothing to WSJT-X and nothing to any radio.
; Map, colors and cutoffs live in map\propmap.html.
; ============================================================

global UDP_HOST := "127.0.0.1"
global UDP_PORT := 2237
global WM_SOCKET := 0x5000          ; private window message for socket events
global sock := -1, wv := 0, wvc := 0

main := Gui("+Resize", "FT8 to CW Map")
main.MarginX := main.MarginY := 0
main.OnEvent("Close", Shutdown)
main.OnEvent("Size", (g, mm, w, h) => (mm != -1 && wvc) ? wvc.Fill() : 0)
main.Show("w1200 h700")

dataDir := EnvGet("LOCALAPPDATA") "\PropMap"
DirCreate(dataDir)
wvc := WebView2.CreateControllerAsync(main.Hwnd, , dataDir).await2()
wv := wvc.CoreWebView2
page := "file:///" StrReplace(StrReplace(A_ScriptDir "\map\propmap.html", "\", "/"), " ", "%20")
wv.Navigate(page)

if !StartUDP() {
    MsgBox("Could not listen on UDP " UDP_HOST ":" UDP_PORT ".`nAnother program may already be using it.", "PropMap", "Icon!")
}
return


; ============================================================
; UDP LISTENER (Winsock, event driven through a window message)
; ============================================================
StartUDP() {
    global sock
    wsadata := Buffer(408, 0)
    if DllCall("Ws2_32\WSAStartup", "UShort", 0x0202, "Ptr", wsadata)
        return false
    sock := DllCall("Ws2_32\socket", "Int", 2, "Int", 2, "Int", 17, "Ptr")   ; AF_INET, SOCK_DGRAM, UDP
    if (sock = -1)
        return false
    sa := Buffer(16, 0)
    NumPut("UShort", 2, sa, 0)
    NumPut("UShort", DllCall("Ws2_32\htons", "UShort", UDP_PORT, "UShort"), sa, 2)
    NumPut("UInt", DllCall("Ws2_32\inet_addr", "AStr", UDP_HOST, "UInt"), sa, 4)
    if DllCall("Ws2_32\bind", "Ptr", sock, "Ptr", sa, "Int", 16) {
        DllCall("Ws2_32\closesocket", "Ptr", sock), sock := -1
        return false
    }
    OnMessage(WM_SOCKET, OnSocket)
    DllCall("Ws2_32\WSAAsyncSelect", "Ptr", sock, "Ptr", main.Hwnd, "UInt", WM_SOCKET, "Int", 1)  ; FD_READ
    return true
}

OnSocket(wParam, lParam, msg, hwnd) {
    static pkt := Buffer(65536, 0)
    loop {
        n := DllCall("Ws2_32\recvfrom", "Ptr", sock, "Ptr", pkt, "Int", pkt.Size, "Int", 0, "Ptr", 0, "Ptr", 0, "Int")
        if (n <= 0)
            break
        try HandlePacket(pkt, n)
    }
}


; ============================================================
; WSJT-X MESSAGE PARSING (Qt QDataStream, big-endian)
; ============================================================
HandlePacket(b, n) {
    if (n < 12 || BE32(b, 0) != 0xADBCCBDA)
        return
    typ := BE32(b, 8)
    off := 12
    ReadStr(b, &off)                         ; Id
    if (typ = 1) {                           ; Status
        dial := BE32(b, off) * 4294967296 + BE32(b, off + 4), off += 8
        mode := ReadStr(b, &off)
        Post('{"type":"status","dial":' dial ',"mode":"' Esc(mode) '"}')
    } else if (typ = 2) {                    ; Decode
        isNew := NumGet(b, off, "UChar"), off += 1
        off += 4                             ; time (ms since midnight)
        snr := BE32(b, off), off += 4
        if (snr >= 0x80000000)
            snr -= 4294967296
        off += 8                             ; delta time (double)
        off += 4                             ; delta frequency
        mode := ReadStr(b, &off)
        text := ReadStr(b, &off)
        lowConf := NumGet(b, off, "UChar"), off += 1
        offAir := (off < n) ? NumGet(b, off, "UChar") : 0
        if (!isNew || lowConf || offAir)
            return
        Post('{"type":"spot","snr":' snr ',"mode":"' Esc(mode) '","msg":"' Esc(text) '"}')
    } else if (typ = 10) {                   ; WSPR Decode
        isNew := NumGet(b, off, "UChar"), off += 1
        off += 4                             ; time
        snr := BE32(b, off), off += 4
        if (snr >= 0x80000000)
            snr -= 4294967296
        off += 8                             ; delta time (double)
        freq := BE32(b, off) * 4294967296 + BE32(b, off + 4), off += 8
        off += 4                             ; drift
        call := ReadStr(b, &off)
        grid := ReadStr(b, &off)
        off += 4                             ; power (dBm)
        offAir := (off < n) ? NumGet(b, off, "UChar") : 0
        if (!isNew || offAir)
            return
        Post('{"type":"wspr","snr":' snr ',"freq":' freq ',"call":"' Esc(call) '","grid":"' Esc(grid) '"}')
    }
}

BE32(b, off) {
    return (NumGet(b, off, "UChar") << 24) | (NumGet(b, off + 1, "UChar") << 16)
         | (NumGet(b, off + 2, "UChar") << 8) | NumGet(b, off + 3, "UChar")
}

ReadStr(b, &off) {
    len := BE32(b, off), off += 4
    if (len = 0xFFFFFFFF || len = 0)
        return ""
    s := StrGet(b.Ptr + off, len, "UTF-8")
    off += len
    return s
}

Esc(s) {
    s := StrReplace(s, "\", "\\")
    return StrReplace(s, '"', '\"')
}

Post(json) {
    global wv
    if wv
        try wv.PostWebMessageAsJson(json)
}

Shutdown(*) {
    global sock, wv, wvc
    if (sock != -1)
        DllCall("Ws2_32\closesocket", "Ptr", sock)
    DllCall("Ws2_32\WSACleanup")
    wv := wvc := 0
    ExitApp
}
```

## Sources
PA3FWM, SNR of digital modes: https://www.pa3fwm.nl/technotes/tn09b.html | K0NR, weak-signal performance of common modulation formats: https://www.amateurradio.com/weak-signal-performance-of-common-modulation-formats/ | WSJT-X User Guide 2.6.0 (Table 7, mode thresholds) | WSJT-X UDP Interface API: https://github.com/n4af/TR4W/wiki/WSJT-X-UDP-Interface-API | Natural Earth GeoJSON (public domain): https://github.com/martynafford/natural-earth-geojson | WebView2 for AHK v2: thqby/ahk2_lib
