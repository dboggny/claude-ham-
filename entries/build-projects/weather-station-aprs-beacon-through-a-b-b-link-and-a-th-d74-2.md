---
title: Weather station APRS beacon through a B.B. Link and a TH-D74 (WeatherFlow WEATHERmeter)
category: build-projects
author: KD2RCQ
tags: [B.B. Link, TH-D74, APRS, weather, WeatherFlow, ESP32, TinyPICO, KISS, wind
    vane]
bands: [2m]
modes: [APRS, KISS, 1200 baud packet]
created: '2026-12-07'
---

## Summary
A fork of the B.B. Link firmware reads a WeatherFlow WEATHERmeter (WFANO-02) over Bluetooth LE and injects an APRS weather packet into the TH-D74's KISS TNC every 10 minutes. The aprs.fi iPhone app keeps working normally. Experimental, tested on one D74.

## Details
The B.B. Link builds the packet, injects it only to the radio, and the radio transmits it on 144.390. Nothing is typed in: the callsign is read from the radio, and position and altitude come from the phone app's own position beacons. It goes out as CALL-13, so it shows as a separate weather station from the phone's position beacons. It reports wind direction, sustained wind, gust, temperature, humidity and sea-level pressure. Sustained wind and direction are a 2-minute mean ending at report time, following the NWS Citizen Weather Observer Program guide, and the gust is the peak since the last report (10 minutes at the default interval). The APRS spec text itself describes shorter windows, a one-minute sustained wind and a 5-minute gust. The 2-minute averaging was added after the bench and field tests below and has only been tested on the computer so far.

Wind speed uses a single linear factor from GPS-referenced car runs (accuracy about plus or minus 15 to 20 percent). Wind direction is the meter's compass heading, so it is only the wind direction if the meter turns into the wind. In testing, temperature and humidity matched nearby airports and weather stations after the meter had settled outdoors, and pressure ran about 1 hPa high.

Reports only reach aprs.fi when an iGate hears the radio, so use a decent antenna; about three out of four reports were heard from an indoor handheld.

Wind vane: the meter is mounted on a 3D-printed vane, the WeatherFlow WEATHERmeter Wind Vane by Kevin (@Kevin_83794) on Printables. It needs one 608 bearing, the base has standard 1/4-20 tripod threading, and there are variants with a printed counterweight (printed at 100% infill), a manual counterweight, or no counterweight. I mounted the meter with its button side toward the tail and its back toward the counterweight, so the back faces into the wind and the compass heading reads as the direction the wind comes from. The meter's compass was calibrated for the upright grip, so keep it upright on the vane. The model is not mine and I have not copied it, so see the original page for the files.

Known limits: it sends only while a phone is connected, and the startup connection can drop the meter and phone links for up to a minute. The radio sometimes is not put into KISS mode at connect, which also happens on a stock B.B. Link. Tested only on one TH-D74, one TinyPICO and one meter; the D75 is untested. Setup steps, the settings to change (declination, SSID), and the code are in the repository, GPL v3.

## Sources
https://github.com/dboggny/bb-link (branch wx-aprs-beacon, see WX-README.md) and https://www.printables.com/model/519486-weatherflow-weathermeter-wind-vane and the NWS CWOP Weather Station Siting, Performance, and Data Quality Guide (https://www.weather.gov/media/epz/mesonet/CWOP-OfficialGuide.pdf)
