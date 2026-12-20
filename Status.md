# Lenovo Xiaoxin Pad Pro 12.7 (TB371FC) — Mainline Linux Status

Mainline Device Tree & kernel bring-up status for the **Lenovo Xiaoxin Pad Pro 12.7** (`lenovo,tb371fc`).

## Device Overview

| Property | Value |
| --- | --- |
| **Device** | Lenovo Xiaoxin Pad Pro 12.7 (`TB371FC`) |
| **SoC** | Qualcomm Snapdragon 870 (`qcom,sm8250`) |
| **Main DTS** | [`arch/arm64/boot/dts/qcom/sm8250-lenovo-tb371fc.dts`](../tree/tb371fc-desktop-linux-6.12/arch/arm64/boot/dts/qcom/sm8250-lenovo-tb371fc.dts) |
| **Base DTS** | [`arch/arm64/boot/dts/qcom/sm8250-lenovo-tb371fc-base.dts`](../tree/tb371fc-desktop-linux-6.12/arch/arm64/boot/dts/qcom/sm8250-lenovo-tb371fc-base.dts) |
| **Defconfig** | [`arch/arm64/configs/vendor/gki_tb371fc_defconfig`](../tree/tb371fc-desktop-linux-6.12/arch/arm64/configs/vendor/gki_tb371fc_defconfig) |

---

## Status Legend

| Icon | Status | Meaning |
| --- | --- | --- |
| ✅ | **Working** | Works fine without noted issues |
| 🟡 | **Workaround** | Works reliably, but currently relies on a workaround |
| ⚠️ | **Partial / Issues** | Partially working or has known limitations |
| 🧪 | **Untested** | Not yet tested |
| 📋 | **Planned** | Not yet implemented; on the roadmap |

---

## Hardware Support Status

> Ordered by priority.

| Subsystem / Feature | Status | Details & Notes |
| --- | --- | --- |
| **Internal UFS Memory** | ✅ Working | Internal UFS storage works. |
| **USB 2.0** | ✅ Working | USB 2.0 host/peripheral functionality works. |
| **Touchscreen** | ✅ Working | Works without known issues (`NT36xxx`).<br>🧪 **Stylus / Pen**: Not tested yet. |
| **Backlight** | ⚠️ Partial / Issues | Uses two independent backlight controllers (`KTZ8866`). Currently, the system adjusts only one, causing uneven brightness across parts of the screen. |
| **Display Controller** | 🟡 Workaround | DRM planes work with direct scanout of overlays (`MDSS/DPU` driving `NT36532` dual-DSI with DSC). First-time initialization has issues, but a stable workaround (initializing the right half first) resolves the problem, after which it works reliably. |
| **Wireless (Wi-Fi / Bluetooth)** | ✅ Working | Wi-Fi and Bluetooth (`QCA6390`) work without issues. |
| **GPU Rendering** | ✅ Working | Reports working OpenGL and Vulkan. |
| **HW Video Decoding** | ✅ Working | Qualcomm Venus reports support for **H.264**, **VP9**, **VP8**, and **HEVC**. |
| **Battery Fuel Gauge** | ✅ Working | Reports current charge level as well as charging/discharging state (`MM8013`). |
| **Charger** | ⚠️ Partial / Issues | Works, but charging is slow. Likely requires the auxiliary charger to be enabled. The SMB5 driver has been backported. |
| **Type-C: USB 3.x** | ✅ Working | USB works at SuperSpeedPlus. |
| **Type-C: Wall Charger (PD)** | ✅ Working | Negotiates USB-PD voltages (**9V** tested; 🧪 **12V** not tested yet). |
| **Type-C: Alt-Modes (DisplayPort)** | ⚠️ Partial / Issues | An external DisplayPort monitor is detected, but no image is displayed yet. |
| **Power Control & Physical Buttons** | ✅ Working | PM8150 Power-ON (`pon`) + GPIO keys: **Power**, **Volume Up**, and **Volume Down** buttons work; **reboot**, **poweroff**, and reboot modes (**bootloader** / **recovery**) confirmed working via PSCI. |
| **Audio Playback (Speakers)** | ✅ Working | 4-channel speaker playback works and has been tested across all four outputs over Primary TDM (`Q6DSP` / `PRIMARY_TDM_RX_0`). |
| **Smart Speaker Amplifiers (`4× TFA9894`)** | ✅ Working | Ported NXP TFA98xx driver (`v6.21.0`, originally from [Goodix-vas/tfa98xx](https://github.com/Goodix-vas/tfa98xx.git)) driving all four `TFA9894` amps on `i2c15` (`0x34`–`0x37`). |
| **Microphones** | ✅ Working | Dual internal analog microphones (`AMIC1`, `AMIC5` via `WCD9385` over SoundWire + `LPASS TX Macro`) work and have been tested with stereo capture. |

---

## Next Planned Work

> Ordered by tentative priority.

1. 📋 **Encrypted Partitions** — Support reading encrypted partitions, primarily to access original firmware files from the `vendor` partition
2. 📋 **Fast Battery Charging** — Enable auxiliary charger (`smb1396`)
3. 📋 **Pen Charger** — Stylus charging support
4. 📋 **Sensors** — Accelerometer, gyroscope, magnetometer, etc.
5. 📋 **SD Card** — External microSD slot
6. 📋 **Cameras** — Front and rear camera sensors
7. 📋 **Fingerprint Sensor** — Biometric reader
8. 📋 **Hall Sensor** — Magnetic cover/lid detection
9. 📋 **External Keyboard Cover** — Pogo-pin / magnetic keyboard cover support

