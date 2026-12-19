# SesimiDuyanVarmi - Hybrid Under-Rubble Disaster Communication Architecture

> **[Türkçe README için tıklayın / Read in Turkish](README.tr.md)**

![Phase](https://img.shields.io/badge/Phase-Android%20%26%20ESP32%20Validation-blue)
![Core Code](https://img.shields.io/badge/Core%20Implementation-Private%20R%26D-lightgrey)
![Platform](https://img.shields.io/badge/v1%20Platforms-Android%20%7C%20ESP32%20%7C%20LoRa%20Sub--GHz-teal)
![iOS Status](https://img.shields.io/badge/iOS-Deferred%20(Post--v1)-orange)
![License](https://img.shields.io/badge/Docs-CC--BY--4.0-green)

An empirical benchmark and technical showcase repository for an offline, disaster-resilient under-rubble communication system combining **fountain-coded BLE emergency signaling**, **ESP32-based building relay boxes (BLE + Sub-GHz LoRa)**, and an **authenticated rescue plane**.

*Scope & source code note:* **v1 targets Android and ESP32-based relay hardware.** iOS app development and iOS background experiments are paused for v1; the completed **iOS E1** foreground benchmark (`iPhone 13 mini`) is retained as a cross-platform reference. Production mobile apps and firmware are kept in a private repository during active R&D, while anonymized datasets, simulation previews, and benchmark reports are shared here.

---

## 1. Motivation

- **Infrastructure collapse during the golden hours:** During the 2023 Kahramanmaraş earthquakes, 2,451 of 8,900 cellular base stations (28%) went offline and backup power lasted only 3–4 hours—overlapping directly with the critical first 6–8 hours for crush syndrome survival (SBB, 2023; Kılıç et al., 2025).
- **Gaps in existing emergency tools:** Satellite SOS requires an unobstructed sky view and manual aiming; AML/ELS requires live cellular coverage; consumer BLE networks (Find My / Find Hub) are closed to rescuers and rely on internet-connected relays.
- **Conscious-first + passive-assisted design:** Manual SOS signaling from the victim's Android device serves as the primary guaranteed path (working with or without a nearby relay box), complemented by optional passive scan wake and ESP32 relay boxes for extended Sub-GHz reach.

---

## 2. System Diagram

<!-- SYSTEM_DIAGRAM:START -->
<!-- TODO: Add system architecture diagram image (e.g., ![System Diagram](assets/media/system_diagram.png)) or Mermaid diagram here manually. -->
*System diagram will be added here.*
<!-- SYSTEM_DIAGRAM:END -->

---

## 3. Security, Encryption & Coding Overview

To remain resilient under heavy packet loss without exposing victim data on field hardware, the system separates **end-to-end encryption** from **fountain coding**:

- **End-to-End Authenticated Encryption (`ChaCha20-Poly1305`):** Victim payloads are encrypted and authenticated on the phone using a standard 16-byte Poly1305 tag with packet metadata bound as Associated Data (AAD) and a unique per-transmission nonce. Field relay boxes (ESP32) never hold decryption keys and forward coded symbols without reading personal data.
- **Open Test Profile (`PassThrough`):** An unencrypted lab mode is supported alongside AEAD mode to isolate radio and codec behavior during controlled testing.
- **Fountain Coding (`RLNC GF(2)` vs. `Carousel`):** Encrypted blocks are split into fixed-size 16-byte symbols transmitted over BLE and forwarded over Sub-GHz LoRa. Random linear combinations over GF(2) allow recovery under high erasure without requiring every specific packet to arrive in order.
- **Optional Link-Layer Protection (ESP32):** Hardware AES acceleration on the ESP32 can be used independently at the LoRa link layer for lightweight frame integrity without altering end-to-end payload encryption.

---

## 4. ESP32 Hardware & Wokwi Simulation

> **Easy editing:** Drop simulation screenshots into `assets/wokwi-sim/` and prototype/field photos into `assets/hardware/`, then uncomment or add rows inside the blocks below.

<!-- WOKWI:START -->
### Wokwi Simulation (`ESP32` Relay Box)

| Item | Details |
|---|---|
| **MCU / Radio Target** | ESP32 (BLE + Sub-GHz LoRa module) |
| **Wokwi Project Link** | `⏳ To be added` |
| **Simulated Scope** | Circuit wiring, sensor/trigger flow, serial monitor logs |

<!-- Uncomment once files are placed in assets/wokwi-sim/:
![Wokwi Circuit](assets/wokwi-sim/circuit.png)
![Wokwi Serial Monitor](assets/wokwi-sim/serial_monitor.png)
-->
<!-- WOKWI:END -->

<!-- HARDWARE:START -->
### Physical Prototype & Field Hardware

| Component | Specification / Status |
|---|---|
| **Controller** | ESP32 (`⏳ Prototype pending`) |
| **Sub-GHz Transceiver** | LoRa 868/869 MHz (`⏳ Prototype pending`) |
| **Power & Enclosure** | `⏳ To be documented` |

<!-- Uncomment once photos are placed in assets/hardware/:
![ESP32 Prototype](assets/hardware/prototype_v1.jpg)
![Field Test Setup](assets/hardware/field_test.jpg)
-->
<!-- HARDWARE:END -->

---

## 5. Validation Matrix

<!-- AUTO:STATUS_MATRIX_EN:START -->
### Track A: Android v1 Protocol, OS & BLE Benchmarks (`T0`–`T7`)

| ID | Experiment | Status | Key Finding |
|---|---|---|---|
| **T0** | Core wire format, AEAD & GF(2) unit tests (`ProtocolGoldenVectorTest`) | ✅ Done | 3/3 JUnit suites passed (golden vector, $K=4$ ChaCha20-Poly1305 under 25% loss + AAD tamper rejection, stale GNSS flag, `ACK`) |
| **T1** | Permission flavors (`.loc` vs. `.noloc`) & OS health check | 🔄 Partial | Passive scan registration (`ARM_OK` / `DISARM_OK`) verified; full flavor comparison pending |
| **T2** | Codec & encryption A/B under erasure (`InMemoryMockBox`, 161 trials) | ✅ Done | 100% decode at 0–20% loss; at 50–70% loss in AEAD ($K=4$), `RLNC_GF2` achieved **2×** `Carousel` decode rate (**50% vs. 25%**); net CPU 2.7–4.8 ms |
| **T3** | Android foreground vs. locked-screen BLE UUID broadcast | ✅ Done (1 run) | Locked screen maintained broadcast (**1.17 → 1.11 pkt/s**, -60.1 dBm); surfaced & fixed rotation loop race |
| **T4** | Radio strategy & link sweep (`Multi-Set` vs. `Single-Set`, interval, TX power, distance, Coded PHY) | 🔄 In Progress (2 runs) | Hardware sustained **8 parallel sets**; $K=4$ ChaCha20 decoded in **446 ms** and **820 ms** at 7.6–8.6 pkt/s (`Single-Set` & distance sweeps pending) |
| **T5** | Duty cycle (`burst/sleep`) & battery soak | ⏳ Pending | — |
| **T6** | State transitions (`SAFE`, triage) & locked reboot recovery | ⏳ Pending | — |
| **T7** | Passive wake & live BLE GATT transfer across OEMs | ⏳ Planned | Requires second Android device or ESP32/PC GATT simulator |

### Track B: ESP32 Box, Sub-GHz LoRa & Security (`E7`–`E12`)

| ID | Experiment | Status | Key Finding |
|---|---|---|---|
| **E7** | Phone → ESP32 Box BLE link budget through 0/1/2 concrete slabs | ⏳ Planned | — |
| **E8** | Sub-GHz Box ↔ Box & Box → Rescuer rubble SF sweep | ⏳ Planned | — |
| **E9** | On-air GF(2) fountain vs. simulation (bursty loss) | ⏳ Planned | — |
| **E10** | Multi-day ESP32 box battery & power profile soak | ⏳ Planned | — |
| **E11** | Regulatory pre-scan (868/869 MHz ISM duty-cycle & power compliance) | ⏳ Planned | — |
| **E12** | Security fuzzing, replay, pollution & spoof tests | ⏳ Planned | — |

### Track C: Archived iOS Baseline (`E1` — Deferred Post-v1)

| ID | Experiment | Status | Key Finding |
|---|---|---|---|
| **E1** | iOS foreground UUID TX vs. cadence (`iPhone 13 mini / iOS 26.3`) | ✅ Archived Baseline (3 runs) | 1 m open: 250 ms optimal (**86.2% RX**, **97.4% decode**, **952 ms** median); 350 ms **100% decode** |
| **E2–E4, E6** | iOS background BLE & iBeacon experiments | ⏸️ Paused (Post-v1) | Suspended while v1 focuses on Android + ESP32 hardware |
<!-- AUTO:STATUS_MATRIX_EN:END -->

---

## 6. Empirical Results

> **Modular layout:** Each experiment is wrapped in its own `<!-- EXP:<ID>:START/END -->` block so new runs can be added or removed independently.

<!-- AUTO:RESULTS_EN:START -->

<!-- EXP:T2_MOCK_AB:START -->
### T2: Core Codec & Encryption A/B (`InMemoryMockBox`, 161 Trials)

*Setup:* Single Android device (`EnkazTest`), i.i.d. Bernoulli erasure ($p \in \{0\%, 20\%, 50\%, 70\%\}$), `repairsPerRound = 8`, fixed `120 ms` simulated GATT latency.

| Codec | Encryption ($K, N$) | $p = 0\%$ | $p = 20\%$ | $p = 50\%$ | $p = 70\%$ | High-Loss Total ($50\%+70\%$) | Mean Total / Net CPU |
|---|---|---|---|---|---|---|---|
| `RLNC_GF2` | `PassThrough` ($K=2, N=10$) | 10/10 (100%) | 10/10 (100%) | 9/10 (90%) | 7/10 (70%) | 16/20 (**80.0%**) | 124.8 ms / ~4.8 ms |
| `CAROUSEL` | `PassThrough` ($K=2, N=10$) | 11/11 (100%) | 10/10 (100%) | 8/10 (80%) | 7/10 (70%) | 15/20 (**75.0%**) | 122.6 ms / ~2.6 ms |
| `RLNC_GF2` | `ChaCha20-Poly1305` ($K=4, N=12$) | 10/10 (100%) | 10/10 (100%) | 8/10 (80%) | 2/10 (20%) | 10/20 (**50.0%**) | 124.8 ms / ~4.8 ms |
| `CAROUSEL` | `ChaCha20-Poly1305` ($K=4, N=12$) | 10/10 (100%) | 10/10 (100%) | 4/10 (40%) | 1/10 (10%) | 5/20 (**25.0%**) | 122.9 ms / ~2.9 ms |

- **Summary:** All 16 cells matched 10,000-trial Monte Carlo expectations within $\pm 1.81\sigma$. Switching from open mode ($K=2$) to full 16-byte tag `ChaCha20-Poly1305` ($K=4$) added `< 0.3 ms` CPU overhead, while `RLNC_GF2` doubled `Carousel`'s decode success under 50–70% erasure.
<!-- EXP:T2_MOCK_AB:END -->

---

<!-- EXP:T3_ANDROID_BG:START -->
### T3: Android Foreground vs. Locked-Screen BLE UUID Continuity

*Setup:* 1 m open line-of-sight, Windows 11 `bleak` scanner, `Adv Interval = 160` (100 ms), synthetic `SID = A1B2C3`.

| Phase | Duration | `SYMBOL_UUID` RX | Mean Rate | Mean / Median RSSI | Median / Max Gap |
|---|---|---|---|---|---|
| `foreground` | 49.5 s | 58 | **1.17 pkt/s** | -60.4 / -59.0 dBm | 216 / 6,742 ms |
| `background_locked` | 81.3 s | 90 | **1.11 pkt/s** (-5.6%) | -60.0 / -60.0 dBm | 228 / 9,636 ms |
| **Total** | **130.8 s** | **148** | **1.13 pkt/s** | **-60.1 / -60.0 dBm** | **225 / 9,636 ms** |

- **Summary:** Screen lock did not stop BLE 128-bit UUID advertising. The run also surfaced a rotation coroutine race (static mask), which was fixed and verified in T4.
<!-- EXP:T3_ANDROID_BG:END -->

---

<!-- EXP:T4_ANDROID_RADIO:START -->
### T4: Android BLE Strategy & Link Benchmarks

*Setup:* 1 m open line-of-sight, `RLNC_GF2` + `ChaCha20-Poly1305` ($K=4$, `repairs=8`), `Adv Interval = 160` (100 ms), `TX = HIGH`.

| Run / Scenario | Strategy & Sets | Span | Frames RX | RX Rate | Unique Masks | Decode Latency | Mean RSSI | Median / Max Δt |
|---|---|---|---|---|---|---|---|---|
| `T4A_multiset_gen47` | `MULTI_SET_OFFLOAD` (`8/8`) | 86.2 s | 739 | **8.57 pkt/s** | 10 | **446 ms** (pkt #9) | -62.7 dBm | 106 / 1,378 ms |
| `T4A_multiset_gen48` | `MULTI_SET_OFFLOAD` (`8/8`) | 87.9 s | 666 | **7.58 pkt/s** | 10 | **820 ms** (pkt #11) | -58.8 dBm | 114 / 971 ms |
| `T4A_singleset_1m` | `SINGLE_SET_ROTATING` (`1/1`) | ⏳ Pending | — | — | — | — | — | — |
| `T4B–T4D` | Interval, distance/wall & Coded PHY sweeps | ⏳ Pending | — | — | — | — | — | — |
<!-- EXP:T4_ANDROID_RADIO:END -->

---

<!-- EXP:E1_IOS_ARCHIVE:START -->
### Archived Baseline — E1: iOS Foreground UUID Transmission (`iPhone 13 mini / iOS 26.3`)

![E1 Cadence Comparison](assets/charts/e1_cadence_comparison.png)

*Preserved as a cross-platform reference; further iOS experiments are paused for v1.*

| Scenario | Device / OS | Distance | Barrier | Cadence | TX / RX Unique | RX Rate | Frames/Sym | Decoded Streams | Median / p95 Decode | Mean RSSI |
|---|---|---|---|---|---|---|---|---|---|---|
| `1m_open_200ms` | iPhone 13 mini / iOS 26.3 | 1.0 m | none | 200 ms | 404 / 307 | 76.0% | 3.29x | 43/48 (89.6%) | 877 / 1854 ms | -62.1 dBm |
| `1m_open_250ms` | iPhone 13 mini / iOS 26.3 | 1.0 m | none | 250 ms | 327 / 282 | 86.2% | 3.70x | 37/38 (97.4%) | 952 / 1824 ms | -59.8 dBm |
| `1m_open_350ms` | iPhone 13 mini / iOS 26.3 | 1.0 m | none | 350 ms | - / 214 | - | 4.59x | 27/27 (100.0%) | 1184 / 1923 ms | -61.9 dBm |
<!-- EXP:E1_IOS_ARCHIVE:END -->

<!-- AUTO:RESULTS_EN:END -->

---

## 7. Repository Structure

```text
├── README.md                          # English project showcase
├── README.tr.md                       # Turkish project showcase
├── LICENSE                            # Repository license terms
├── docs/
│   └── literature-and-alternatives.md # Peer-reviewed outage data & alternatives
├── experiments/
│   ├── custom_status.json             # Status overrides for validation matrix
│   ├── data/                          # Anonymized raw CSVs & metadata.json per run
│   └── scripts/
│       └── sync_showcase.py           # Anonymizes runs, rebuilds charts & updates READMEs
└── assets/
    ├── charts/                        # Benchmark charts
    ├── wokwi-sim/                     # Wokwi circuit & serial monitor screenshots
    ├── hardware/                      # ESP32 prototype & field test photos
    └── media/                         # System diagram & app UI screenshots
```

### Reproducing Tables & Charts

```bash
python experiments/scripts/sync_showcase.py --rebuild-only
```
### Reproducing Tables & Charts

```bash
python experiments/scripts/sync_showcase.py --rebuild-only
```
