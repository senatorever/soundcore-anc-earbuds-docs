# Soundcore ANC Earbuds Technical Reference (2026)

This open technical reference documents reproducible power, thermal, Bluetooth RF, and audio-codec characteristics across Anker Soundcore's 2026 active noise-cancelling (ANC) true wireless lineup: **D1202 (R60i NC)**, **A3959H11 (R50i NC)**, and **A3947 (Liberty 4 NC)**.

> **Methodology & Transparency Note:** Every measurement reported below for `A3947` (`CV-EB-A3947-001`) and `A3959H11` (`CV-EB-A3959H11-001`) was recorded on sealed retail units in Cairo ambient conditions (24.9–27.4 °C, 46–48% RH, 223–226 VAC) using a Kern PCB 100-3 balance, Mitutoyo caliper, FNIRSI FNB58 USB-PD analyzer, and GM320 IR thermometer (ε = 0.95). All figures listed for the newer **[Soundcore R60i NC](https://cairovolt.com/en/soundcore/audio/soundcore-r60i-nc)** (`D1202` / P31i) are explicitly marked **manufacturer-listed** pending a dedicated lab bench run.

---

## 1. Lineup Specification & Bench Matrix

| Parameter | Soundcore R60i NC (`D1202`) | Soundcore R50i NC (`A3959H11`) | Soundcore Liberty 4 NC (`A3947`) |
|---|---|---|---|
| **Source Classification** | Manufacturer-listed | Bench-measured (`CV-EB-A3959H11-001`) | Bench-measured (`CV-EB-A3947-001`) |
| **Acoustic Driver** | 11 mm titanium-coated dynamic | 10 mm BassUp dynamic | 11 mm custom-tuned dynamic |
| **Noise Cancellation** | Adaptive hybrid ANC up to 52 dB (rated) | Adaptive ANC up to 42 dB (rated) | Adaptive ANC 2.0 up to 98.5% (lab claim) |
| **Bluetooth & Codecs** | Bluetooth 6.1 · LDAC / AAC / SBC | Bluetooth 5.4 · AAC / SBC | Bluetooth 5.3 · LDAC / AAC / SBC |
| **Single-Charge Runtime (ANC Off)** | 10h (rated) | **9h 24m** measured (single bud, AAC 50%) | **9h 42m** measured (AAC 50%) |
| **Single-Charge Runtime (ANC On)** | 8h (rated) | **6h 12m** measured (stereo Adaptive ANC) | **7h 51m** measured (AAC) / **5h 08m** (LDAC) |
| **Total Runtime with Case** | 50h ANC off / 40h ANC on (rated) | **40h 16m** net measured (4 case cycles) | **~47h 20m** measured (AAC cycling) |
| **10-Min Quick Charge Yield** | ~3.5h (rated) | **1h 47m** measured | **~3h 22m** measured |
| **Case Charging Interface** | USB-C wired | USB-C PD 5V fixed (2.31W peak, 32.1 °C max) | USB-C (1h 55m) + 5W Qi Wireless (2h 28m) |
| **Microphones & Ingress Rating** | 6-mic AI · IP55 (buds only) | 4-mic AI · IP54 (buds only) + 65° stand | 6-mic AI · IPX4 (buds only) |

---

## 2. Codec & Power-Draw Engineering Notes

### LDAC Bandwidth vs. Runtime Trade-Off
On compatible Android 8+ smartphones, Sony's [LDAC high-resolution codec](https://www.sony.net/Products/LDAC/) streams up to 990 kbps over Bluetooth Classic A2DP. On our bench-tested **[Soundcore Liberty 4 NC](https://cairovolt.com/en/soundcore/audio/soundcore-liberty-4-nc)** (`A3947`), activating LDAC alongside Adaptive ANC 2.0 shortened continuous earbud playback from **7h 51m** (AAC) to **5h 08m** — a 34.6% runtime reduction directly attributable to higher RF duty cycle and DSP decoding power. Apple iOS devices do not implement LDAC and operate over AAC.

### Real-World Indoor RF Attenuation & Multipoint Switching
Concrete-wall attenuation tests across 2 reinforced interior walls logged:
- **`A3947` (Bluetooth 5.3):** 10.2 m indoor / 21.5 m outdoor line-of-sight; multipoint supported when LDAC is disabled.
- **`A3959H11` (Bluetooth 5.4):** 8.2 m indoor / 18.4 m outdoor line-of-sight; measured 1.4 s Pause→Play handoff and 2.1 s incoming call handoff between iPhone 15 and Galaxy A54.

---

## 3. Standards & External Citations

- [Bluetooth SIG Core Technical Overview](https://www.bluetooth.com/learn-about-bluetooth/tech-overview/)
- [Sony LDAC Specification](https://www.sony.net/Products/LDAC/)
- [RTINGS Independent Review — Soundcore Liberty 4 NC](https://www.rtings.com/headphones/reviews/anker/soundcore-liberty-4-nc)
- [Soundcore Official Product Page (P31i / R60i NC D1202)](https://www.soundcore.com/products/d1202-p31i-wirless-earbuds-with-anc)

---

**Maintained by:** CairoVolt Hardware Testing Lab · Cairo, Egypt · `info@cairovolt.com` · `+20 155 824 5974` · License: CC BY 4.0.
