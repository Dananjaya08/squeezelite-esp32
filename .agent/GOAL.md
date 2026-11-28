# Project Goal & Target Specifications

## 1. Project Vision
Build a dedicated **I2S audio output** backend for **squeezelite-esp32** on the **ESP32-S3**, using a **PCM5102A DAC module** for analog audio output. This allows an ESP32-S3 development board to act as a standalone Logitech Media Server (LMS) player, streaming high-quality digital audio over I2S to the PCM5102A DAC for analog output to amplifiers or headphones.

---

## 2. Hardware Environment & Topology

```
+-------------------------------------------------------------+
|                     ESP32-S3 (N16R8)                        |
|  - 16MB Flash, 8MB Octal PSRAM                              |
|  - UART USB-C Port  -----> PC (Flashing & Serial Logs)      |
|  - I2S Bus           -----> PCM5102A DAC Module              |
+-------------------------------------------------------------+
         |          |          |
     GPIO12(BCK) GPIO13(WS) GPIO14(DOUT)
         |          |          |
         v          v          v
+-------------------------------+
|       PCM5102A DAC Module     |
|  SCK = GND (auto-generate)   |
|  FMT = GND (I2S standard)    |
|  XMT = 3.3V (unmuted)        |
+-------------------------------+
                |
                v
      Analog Audio Out (L/R)
      To Amplifier / Headphones
```

### Hardware Facts & Constraints
1. **I2S Pin Assignment (ESP32-S3)**:
   - GPIO 12 = BCK (Bit Clock)
   - GPIO 13 = WS / LRCK (Word Select)
   - GPIO 14 = DO (Data Out)
   - MCK = Not required (PCM5102A uses internal PLL from BCK)
2. **PCM5102A Module Configuration**:
   - SCK → GND (internal clock generation from BCK)
   - FMT → GND (I2S standard format)
   - XMT → 3.3V (de-emphasis off, unmuted)
3. **Octal PSRAM Constraints**:
   - Octal PSRAM occupies GPIO35, GPIO36, and GPIO37. These GPIOs must remain untouched.
   - **Critical**: PSRAM is **not DMA-capable**. Audio DMA buffers reside in internal SRAM.
4. **Target Audio Formats**:
   - **Primary Target**: 44.1 kHz / 16-bit Stereo PCM (Red Book CD audio standard).
   - **Supported**: Up to 192 kHz / 32-bit (limited by PCM5102A max 384 kHz).

---

## 3. Success Criteria
- [x] Phase 0: Complete architecture analysis, verify IDF v4.4.8 compatibility.
- [x] Phase 1: I2S pin configuration and PCM5102A wiring verified.
- [ ] Phase 2: Build firmware with I2S output (`-o I2S`) and flash to ESP32-S3.
- [ ] Phase 3: Verify audio playback from LMS through PCM5102A DAC.
