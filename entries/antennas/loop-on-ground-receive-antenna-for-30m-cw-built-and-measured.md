---
title: Loop on Ground receive antenna for 30m CW, built and measured step by step
category: antennas
author: KD2RCQ
tags: [LoG, loop-on-ground, receive, transformer, BN-73-202, RG-6, RigExpert]
bands: [30m, 40m, 80m]
modes: [CW]
created: '2026-12-01'
---

## Summary
A 60 ft Loop on Ground receive antenna with swappable matching transformers. Every part was tested after it was built and before the next step. Includes loop impedance data, transformer bench sweeps and lessons learned.

## Details
Goal: quieter receive on an urban lot, with the long-term target of copying VK/Australia on 30m CW.

Design: 60 ft loop of 12 AWG stranded copper, about 15x15 ft square. It was first laid on grass, then buried about 1 inch under sod. The feedline is 30 ft of direct-burial RG-6 (75 ohm, F connectors) with an FT240-31 choke at each end. Measured one-way line loss was 0.46 dB. There is no ground rod. The loop feeds the transformer only.

Why a transformer: the loop measured about 250-520 ohms resistive across HF on dry grass, so a transformer steps that down toward 75 ohm RG-6. KK5JY specifies 9:1 as a compromise, not a measured match. I built a lower ratio first and kept the 9:1 unit for a later A/B test.

Transformers: A is 5:2 turns on a BN-73-202 binocular core wound with Cat5 conductor, and is deployed. B is 5:2 turns (6.25:1) on a BN-73-202 wound with #30 enameled magnet wire. C (planned) is 6:2 turns (9:1).

Build lesson: my first #30 attempt had the enamel nicked by the sharp core hole edges, exposing copper. For B I filed all four hole rims first, sanded the enamel off the wire ends with 400 grit and tinned them. I checked continuity before touching the core.

Test sequence: continuity end to end on the wire. Isolation from the core and between windings on an analog meter's Rx1 range. Ferrite will beep on a continuity tester but show no movement on Rx1, so Rx1 is the isolation check. Then pull tests and continuity at every solder joint, then the bench sweep.

Bench sweep method: RigExpert Stick 230 with AntScope2, reference impedance set to 75 ohm (not 50), 3.5 to 29.7 MHz, 770 points. I checked the instrument first with two 150 ohm resistors in parallel on a double-female F adapter, and it read honestly. I put a 470 ohm 1% resistor across the transformer's binding posts as the load. Hand-holding resistor leads during a sweep gave garbage data, so use a fixture.

Transformer B results: 79.8 + j16.6 ohm at 10.1 MHz, against a predicted 75.2 ohm, which is within 6%. SWR is 1.15 at 3.5 MHz, rising to 2.08 at 28 MHz. Mismatch loss on 40m and 80m is 0.03-0.05 dB. Self-resonance is at about 18 MHz, where X crosses zero and R peaks near 120 ohm. That is winding inductance ringing against interwinding capacitance, not simple leakage.

Loop results: after burial, a sweep directly at the loop (no transformer, 50 ohm reference, over 48 hours since rain) showed R dropping to 160-290 ohm and X negative across HF. The loop's first resonance moved below 3.5 MHz because of capacitance to soil. Wet soil does the same, and no transformer ratio recovers it. This suggests the real value is lower than 400-500 ohm, so 9:1 may not be optimal.

Method notes: keep the 30 ft feedline out of impedance sweeps, because line length rotates R and X (SWR survives, R and X do not). Start a sweep slightly below the target frequency, because a target at the start endpoint drops data. Log date, weather and days since rain with every sweep, since a ground-coupled loop moves with soil moisture.

Not done yet: on-air A/B/C comparison at the F connector, post-rain recovery sweeps and a re-sweep after the sod settles. I'll judge performance by copy quality, not S-meter, and check path openings on RBN and PSK Reporter first.

## Sources
My own bench measurements. KK5JY's LoG writeup for the 9:1 starting point.
