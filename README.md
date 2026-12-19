# SesimiDuyanVarmi - Hybrid Under-Rubble Disaster Communication Architecture (v2)

# Hybrid Under-Rubble Disaster Communication Architecture (v2.1)

> **[Türkçe README için tıklayın / Read in Turkish](README.tr.md)**

![Phase](https://img.shields.io/badge/Phase-Android%20Field%20Validation-blue)
![Core Code](https://img.shields.io/badge/Core%20Implementation-Private%20R%26D-lightgrey)
![Platform](https://img.shields.io/badge/v1%20Platforms-Android%20%7C%20nRF52840%20%7C%20SX1262-teal)
![iOS Status](https://img.shields.io/badge/iOS-Deferred%20(Post--v1)-orange)
![License](https://img.shields.io/badge/Docs-CC--BY--4.0-green)

An open technical specification, threat model, and reproducible empirical benchmark repository for an offline, disaster-resilient under-rubble communication system combining **conscious-first & passive-assisted BLE fountain-coded UUID symbols**, **building-mounted Sub-GHz relay boxes**, and an **authenticated rescue plane**.

*Note on platform scope & source code:* **v1 targets Android (API 26–35)** and embedded relay boxes. iOS app development and iOS-specific OS experiments (`E2`–`E4`, `E6`) are paused and deferred past v1 due to OS background BLE constraints; the completed **iOS E1** foreground benchmark is preserved below as a cross-platform baseline. Production apps and firmware remain in a private repository during active R&D, while protocol specifications, anonymized experiment datasets, and verification pipelines are published here.

---

## 1. Why This Architecture Exists

- **Infrastructure collapse meets the medical golden hours:** During the 2023 Kahramanmaraş earthquakes, 2,451 of 8,900 cellular base stations (28%) went offline, while diesel generators and battery backups lasted only 3–4 hours—overlapping directly with the critical first 6–8 hours for crush syndrome and entrapment survival (SBB, 2023; Kılıç et al., 2025).
- **Blind spots of existing phone emergency tools:** Satellite SOS requires an unobstructed sky view and active manual pointing; AML/ELS requires a live cellular tower; consumer BLE networks (Find My / Find Hub) are closed to rescuers and rely on internet-connected civilian relays.
- **Conscious-first reliability with passive best-effort coverage:** Relying solely on OS background wake makes survival depend on fragile OEM power policies. Separating the **trigger layer** from the **coding/transport engine** establishes manual conscious SOS (Android `connectedDevice` foreground service with hardware multi-set offload and duty-cycling) as the guaranteed primary path—working with or without a nearby box—while retaining `PendingIntent` passive scan wake and `directBootAware` persistence as an optional secondary safety layer.

---

## 2. System Overview

```mermaid
flowchart LR
  subgraph V[Victim Side — Android v1]
    T1[Manual Conscious SOS<br/>Primary Guaranteed Path]
    T2[Passive PendingIntent Wake<br/>Best-Effort / Direct Boot]
    E[Pluggable Core Engine<br/>14 B CORE + ChaCha20-Poly1305 + GF2 RLNC]
    T1 --> E
    T2 -.-> E
    B1[Home Box A<br/>nRF52840 / ESP32 + SX1262]
    B2[Neighbor Box B]
  end
  subgraph R[Rescue Plane]
    D[Rescuer Dongle / App<br/>Authorized Beacon + Decoder]
    C[Civilian Relay<br/>BLE UUID Scanner]
    S[(Backend<br/>AEAD Verify + Map)]
  end
  E -->|"Single-Mutex GATT Drop (INFO / CCCD / INGEST / ACK)"| B1
  E -->|"GATT Drop"| B2
  E -.->|"128-bit UUID Adverts (Single/Multi-Set + Coded PHY)"| C
  E -.->|"Direct BLE UUID Adverts"| D
  B1 <-->|"16 B RLNC Symbols (Sub-GHz)"| B2
  B1 -->|"869.4 MHz Boost Band"| D
  B1 -.->|"BLE Adverts"| C
  D --> S
  C --> S
```

### Core Engineering Decisions (v2.1 Locked Spec)

| ID | Decision | Rationale |
|---|---|---|
| **D1** | Unified **16-byte symbol** (`8 B header + 8 B DATA`, `MAGIC=0xE`, canonical big-endian) | Zero re-encoding on relays; identical wire format across BLE 128-bit UUIDs, GATT `INGEST`, and Sub-GHz frames |
| **D2** | Pluggable bidirectional `SymbolCodec`: Systematic + dense random **GF(2) RLNC** (explicit 12-bit mask, $K \le 12$) vs. `Carousel` baseline | Relays recode without decoding; built-in incremental GF(2) decoder enables end-to-end rank and latency verification |
| **D3** | Per-device **ChaCha20-Poly1305** with **standard untruncated 16-byte tag**, 6-byte header (`Bytes 0..5`) bound as AAD, and install-salted 12-byte nonce | Eliminates custom truncated-MAC crypto while keeping $K=4$ with **0 B padding** (`2 B CTR16 + 14 B CORE + 16 B Tag = 32 B`); open `PassThrough` (`VER=2`, $K=2$) available for lab testing |
| **D4** | Split payload: **14-byte `CORE`** ($K=4$) and optional **30-byte `DETAIL`** ($K=6$) | `CORE` packs immutable 40-bit structural address (building/floor/flat/room), dynamic 48-bit GNSS with `fix_age_log_min` staleness flag (`0xFF`), battery/motion/flags, and triage code |
| **D5/D6** | **Android-first** `connectedDevice` Foreground Service (`Single-Set` / `Multi-Set Offload` + `AlarmManager.setAndAllowWhileIdle` duty cycle), `Single-Mutex GattOperationQueue` (`CCCD 0x2902` + 7 B `ACK`), `directBootAware` + Device-Protected Storage | Survives screen lock, Doze, and locked post-reboot (`LOCKED_BOOT_COMPLETED`); avoids `SCHEDULE_EXACT_ALARM` and GATT `status=133` leaks; iOS deferred post-v1 |
| **D7/D8** | Leaderless Trickle mesh + BTK-compliant 868/869 MHz duty-cycle buckets | No clock sync needed; respects 1% baseline / 10% authorized boost caps |

---

## 3. Validation Matrix

> **How to update this matrix:** Each track is modular. Update statuses (`✅ Done`, `🔄 In Progress`, `⏳ Pending`, `⏸️ Paused`) directly in the relevant table or via `experiments/custom_status.json`.

<!-- AUTO:STATUS_MATRIX_EN:START -->
### Track A: Android v1 Protocol, OS & BLE Benchmarks (`T0`–`T7`)

| ID | Experiment | Status | Key Finding |
|---|---|---|---|
| **T0** | Core wire format, UUID byte order, AEAD & GF(2) unit tests (`ProtocolGoldenVectorTest`) | ✅ Done | 3/3 JUnit suites passed: Golden UUID (`e801a1b2-c305-0001-0001-123450c0c2b8`), $K=4$ ChaCha20-Poly1305 under 25% loss + AAD tamper rejection, stale GNSS `0xFF`, 7 B `ACK` |
| **T1** | Permission flavors (`scanWithLocation` `.loc` vs. `scanNeverForLocation` `.noloc`) & OS health | 🔄 Partial | `ARM_OK` (`BOX_SVC`) & `DISARM_OK` confirmed on test device; full `.loc` vs. `.noloc` comparison table pending |
| **T2** | Codec & crypto A/B under Bernoulli erasure (`InMemoryMockBox`, `RLNC_GF2` vs. `Carousel`, $K=2/4$) | ✅ Done (161 trials) | 100% decode at 0–20% loss; at 50–70% loss under AEAD ($K=4$), `RLNC_GF2` achieved **2×** `Carousel` decode rate (**50% vs. 25%**); net CPU cost 2.7–4.8 ms (<0.3 ms crypto delta) |
| **T3** | Android foreground vs. locked-screen BLE UUID broadcast (Android E2 check) | ✅ Done (1 run) | Locked screen maintained broadcast (**1.17 → 1.11 pkt/s**, -60.1 dBm, `d5_confirmed_no_bg_uuid: false`); surfaced & resolved `UuidAdvertiser` coroutine rotation race |
| **T4** | Radio strategy & link sweep: `Multi-Set Offload` vs. `Single-Set`, interval, TX power, distance, Coded PHY | 🔄 In Progress (2 runs) | Hardware supports **8 parallel `AdvertisingSet`s** (`hitLimit=false`); $K=4$ ChaCha20 decoded in **446 ms** and **820 ms** at 7.6–8.6 pkt/s (`Single-Set` & distance sweeps pending) |
| **T5** | Adaptive duty cycle (`burst/sleep` via `setAndAllowWhileIdle`) & battery soak | ⏳ Pending | — |
| **T6** | State transitions (`SAFE`, triage) & `LOCKED_BOOT_COMPLETED` Direct Boot recovery | ⏳ Pending | — |
| **T7** | Passive `PendingIntent` wake (E5) & live BLE GATT transfer (`INFO`/`CCCD`/`INGEST`/`ACK`) across OEMs | ⏳ Planned | Requires second Android device or Windows `BOX_SVC` GATT simulator |

### Track B: Hardware Box, Sub-GHz & Security (`E7`–`E12`)

| ID | Experiment | Status | Key Finding |
|---|---|---|---|
| **E7** | Phone → Box BLE link budget through 0/1/2 concrete slabs | ⏳ Planned | — |
| **E8** | Sub-GHz Box ↔ Box & Box → Dongle rubble SF sweep | ⏳ Planned | — |
| **E9** | On-air GF(2) fountain vs. simulation (bursty loss) | ⏳ Planned | — |
| **E10** | 7-day LiFePO4 power profile soak | ⏳ Planned | — |
| **E11** | Regulatory pre-scan (125 kHz in 869.4–869.65 MHz 500 mW) | ⏳ Planned | — |
| **E12** | Security fuzzing, replay, pollution & spoof tests | ⏳ Planned | — |

### Track C: Archived iOS Baseline (`E1`–`E4`, `E6` — Deferred Post-v1)

| ID | Experiment | Status | Key Finding |
|---|---|---|---|
| **E1** | iOS foreground UUID TX vs. cadence (`iPhone13mini / iOS 26.3`) | ✅ Archived Baseline (3 runs) | 1 m open: 250 ms optimal (**86.2% RX**, **97.4% decode**, **952 ms** median); 350 ms **100% decode** |
| **E2–E4, E6** | iOS background UUID, mfg-data scan, iBeacon wake & GATT wake window | ⏸️ Paused (Post-v1) | Suspended while v1 focuses on Android + hardware relay plane |
<!-- AUTO:STATUS_MATRIX_EN:END -->

---

## 4. Empirical Results

> **Modular layout:** Each experiment lives inside its own `<!-- EXP:<ID>:START/END -->` block so new runs can be added, updated, or archived independently without editing surrounding sections.

<!-- AUTO:RESULTS_EN:START -->

<!-- EXP:T2_MOCK_AB:START -->
### T2: Core Codec & Cryptography A/B Benchmark (`InMemoryMockBox`, 161 Trials)

*Setup:* Single Android device running `EnkazTest` (`InMemoryMockBox`), i.i.d. Bernoulli symbol erasure channel ($p \in \{0.0, 0.2, 0.5, 0.7\}$), `repairsPerRound = 8` ($N=10$ for $K=2$, $N=12$ for $K=4$), fixed `120 ms` simulated GATT latency. Sources: `android_enkaz_events.csv` (81 trials) + `android_enkaz_events (1).csv` (80 trials).

| Codec | Sealer ($K$, $N$) | $p = 0\%$ | $p = 20\%$ | $p = 50\%$ | $p = 70\%$ | High-Loss Total ($50\%+70\%$) | Mean Total / Net CPU |
|---|---|---|---|---|---|---|---|
| `RLNC_GF2` | `PassThrough` ($K=2, N=10$) | 10/10 (**100%**) | 10/10 (**100%**) | 9/10 (**90%**) | 7/10 (**70%**) | 16/20 (**80.0%**) | 124.8 ms / **~4.8 ms** |
| `CAROUSEL` | `PassThrough` ($K=2, N=10$) | 11/11 (**100%**) | 10/10 (**100%**) | 8/10 (**80%**) | 7/10 (**70%**) | 15/20 (**75.0%**) | 122.6 ms / **~2.6 ms** |
| `RLNC_GF2` | `ChaCha20-Poly1305` ($K=4, N=12$) | 10/10 (**100%**) | 10/10 (**100%**) | 8/10 (**80%**) | 2/10 (**20%**) | 10/20 (**50.0%**) | 124.8 ms / **~4.8 ms** |
| `CAROUSEL` | `ChaCha20-Poly1305` ($K=4, N=12$) | 10/10 (**100%**) | 10/10 (**100%**) | 4/10 (**40%**) | 1/10 (**10%**) | 5/20 (**25.0%**) | 122.9 ms / **~2.9 ms** |

- **Key observations from `T2`:**
  - **2× advantage in production AEAD mode ($K=4$):** Under high erasure ($50\%$ and $70\%$), `RLNC_GF2` decoded **10/20 (50%)** vs. `Carousel`'s **5/20 (25%)**. Overall across all 80 high-loss trials, `RLNC_GF2` outperformed `Carousel` **65.0% vs. 50.0%**.
  - **Coupon-collector bottleneck exposed:** At $p=50\%, K=4$, `Carousel` stalled at `rank=3` in 3 separate trials despite receiving 4–6 symbols ($rx \ge K$), whereas `RLNC_GF2` resolved missing slices via random XOR combinations. At $p=20\%, K=4$, `RLNC_GF2` also lowered received-symbol variance ($\sigma_{rx}$: `1.85` → `1.06`, max `rx=7` vs. `9`).
  - **Information-theoretic single-round ceiling ($p=70\%, K=4$):** Expected received symbols per 12-symbol round is $12 \times 0.3 = 3.6 < 4$, confirming that multi-round fresh repair generation (`regenerateRepairs`) in `EmergencyBeaconService` is mandatory under heavy attenuation.
  - **Negligible cryptographic overhead:** Across all 161 trials ($123.76 \pm 1.58\text{ ms}$, median `123.0 ms`), switching from `PassThrough` ($K=2$) to full 16-byte tag `ChaCha20-Poly1305` ($K=4$) added **< 0.3 ms** of CPU time.
  - **Methodological bounds:** All 16 cells fell within $\pm 1.81\sigma$ of 10,000-trial Monte Carlo expectations. Small-sample binomial variance occurred at $p=50\%, K=4$ (observed channel loss `35.7%` for `RLNC_GF2` vs. `58.3%` for `Carousel`), and i.i.d. Bernoulli erasure represents an optimistic upper bound relative to bursty real-world BLE fading.
  - **Passive wake registration check:** `ARM_OK` (`BOX_SVC=e5a70001-454e-4b41-5a32-000000000001`) and `DISARM_OK` events verified error-free `PendingIntent` scan registration and teardown on the test device.
<!-- EXP:T2_MOCK_AB:END -->

---

<!-- EXP:T3_ANDROID_BG:START -->
### T3 (Android E2): Foreground vs. Locked-Screen BLE UUID Continuity

*Setup:* Android `EmergencyBeaconService` (`connectedDevice`), 1 m open line-of-sight, Windows 11 `bleak` scanner (`e1_e2_scanner.py`), `Adv Interval = 160` (100 ms), `SID = A1B2C3`, `GEN = 46`.

| Phase | Duration | `SYMBOL_UUID` RX | Apple Overflow | Mean Rate | Mean / Median RSSI | Median / Max Gap |
|---|---|---|---|---|---|---|
| `foreground` | 49.5 s | 58 | 0 | **1.17 pkt/s** | -60.4 / -59.0 dBm | 216 / 6,742 ms |
| `background_locked` | 81.3 s | 90 | 0 | **1.11 pkt/s** (-5.6%) | -60.0 / -60.0 dBm | 228 / 9,636 ms |
| **Total** | **130.8 s** | **148** | **0** | **1.13 pkt/s** | **-60.1 / -60.0 dBm** | **225 / 9,636 ms** |

- **Result:** Screen lock did not interrupt or degrade BLE 128-bit UUID advertising (`d5_confirmed_no_bg_uuid: false`).
- **Diagnostic finding fixed:** All 148 packets carried a static `MASK=008` due to a coroutine launch race (`rotationJob?.isActive` evaluated before assignment) in `UuidAdvertiser.kt`, which also triggered Windows scanner duplicate caching (3–5 s gaps). Refactored to `CoroutineScope.isActive` and verified in T4 below.
<!-- EXP:T3_ANDROID_BG:END -->

---

<!-- EXP:T4_ANDROID_RADIO:START -->
### T4: Android BLE Strategy, Hardware Offload & Radio Benchmarks

*Setup:* 1 m open line-of-sight, `RLNC_GF2` + `ChaCha20-Poly1305` ($K=4$, 16 B tag, `repairs=8`), `Adv Interval = 160` (100 ms), `TX = HIGH`, `offloadRefreshMs = 30 s`, `boxMode = IN_MEMORY_MOCK` (no concurrent BLE scan on phone).

| Run / Scenario | Strategy & Active Sets | Span | Frames RX | RX Rate | Unique Masks | Decode Latency (Pkt #) | Mean RSSI | Median / p95 / Max Δt |
|---|---|---|---|---|---|---|---|---|
| `T4A_multiset_gen47` | `MULTI_SET_OFFLOAD` (`8/8`, `hitLimit=false`) | 86.2 s | 739 | **8.57 pkt/s** | 10 (6 in 0–30 s) | **446 ms** (#9: 4 uniq + 5 dup) | -62.7 dBm | 106 / 346 / 1,378 ms |
| `T4A_multiset_gen48` | `MULTI_SET_OFFLOAD` (`8/8`, `hitLimit=false`) | 87.9 s | 666 | **7.58 pkt/s** | 10 (6 in 0–30 s) | **820 ms** (#11: 4 uniq + 7 dup) | -58.8 dBm | 114 / 367 / 971 ms |
| `T4A_singleset_1m` | `SINGLE_SET_ROTATING` (`1/1`, 250 ms) | ⏳ Pending | — | — | — | — | — | — |
| `T4B_interval_sweep` | `Single-Set` @ `160` vs. `320` units | ⏳ Pending | — | — | — | — | — | — |
| `T4C_distance_barrier` | 1 m (`HIGH`/`LOW`), 5 m, 10 m, 1 wall | ⏳ Pending | — | — | — | — | — | — |
| `T4D_coded_phy` | Parallel Extended / Coded PHY check | ⏳ Pending | — | — | — | — | — | — |

- **Key observations from `T4A`:**
  - **Hardware offload confirmed:** The device sustained 8 simultaneous `AdvertisingSet`s (`24.5–29.3%` of packets arrived within `≤ 25 ms` of another set) and refreshed repair masks cleanly at 30 s and 60 s (`ADV_OFFLOAD_REFRESH`).
  - **Eliminated long stalls:** Fixing symbol rotation raised throughput from `1.13 pkt/s` (T3) to `7.58–8.57 pkt/s` and reduced `> 1 s` gaps to `2 / 1,403` intervals (`0.1%`).
  - **Identified optimization:** Sampling repair masks with replacement caused duplicate masks across the 8 parallel slots (only 6 unique masks in the first 30 s, adding 5–7 duplicate packets before rank=4). Switching repair generation to sampling without replacement is queued for the next codec revision.
<!-- EXP:T4_ANDROID_RADIO:END -->

---

<!-- EXP:UPCOMING_ANDROID_QUEUE:START -->
### Upcoming Android Benchmark Placeholders (`T1`, `T5`, `T6`, `T7`)

*Dedicated `<!-- EXP:... -->` result tables for `T1` (`.loc` vs. `.noloc` permission matrix), `T5` (adaptive duty cycle & battery soak), `T6` (`SAFE` & Direct Boot reboot recovery), and `T7` (live BLE GATT & OEM `PendingIntent` wake) will be populated here as runs complete.*
<!-- EXP:UPCOMING_ANDROID_QUEUE:END -->

---

<!-- EXP:E1_IOS_ARCHIVE:START -->
### Archived Baseline — E1: iOS Foreground UUID Transmission (`iPhone13mini / iOS 26.3`)

![E1 Cadence Comparison](assets/charts/e1_cadence_comparison.png)

*Preserved as a cross-platform reference; further iOS experiments are paused for v1.*

| Scenario | Device / iOS | Distance | Barrier | Cadence | TX / RX Unique | RX Rate | Frames/Sym | Decoded Streams | Median / p95 Decode | Mean RSSI |
|---|---|---|---|---|---|---|---|---|---|---|
| `1m_open_200ms` | iPhone13mini / 26.3 | 1.0 m | none | 200 ms | 404 / 307 | 76.0% | 3.29x | 43/48 (89.6%) | 877 / 1854 ms | -62.1 dBm |
| `1m_open_250ms` | iPhone13mini / 26.3 | 1.0 m | none | 250 ms | 327 / 282 | 86.2% | 3.70x | 37/38 (97.4%) | 952 / 1824 ms | -59.8 dBm |
| `1m_open_350ms` | iPhone13mini / 26.3 | 1.0 m | none | 350 ms | - / 214 | - | 4.59x | 27/27 (100.0%) | 1184 / 1923 ms | -61.9 dBm |
<!-- EXP:E1_IOS_ARCHIVE:END -->

<!-- AUTO:RESULTS_EN:END -->

---

## 5. Repository Structure

```text
├── README.md                          # English project showcase
├── README.tr.md                       # Turkish project showcase
├── docs/
│   ├── architecture-v2.md             # Full architecture, packet layout, FSMs & threat model
│   └── literature-and-alternatives.md # Peer-reviewed outage data & iOS/Android alternatives
├── experiments/
│   ├── custom_status.json             # Status overrides for Android & hardware tracks (T1–T7, E7–E12)
│   ├── data/                          # Anonymized raw CSVs & metadata.json per experiment
│   └── scripts/
│       └── sync_showcase.py           # Anonymizes runs, regenerates charts & updates READMEs
└── assets/
    ├── charts/                        # Auto-generated benchmark charts
    └── media/                         # UI screenshots & hardware photos
```

### Reproducing Tables & Charts

```bash
python experiments/scripts/sync_showcase.py --rebuild-only
```
