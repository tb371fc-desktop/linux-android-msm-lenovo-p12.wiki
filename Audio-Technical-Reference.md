# Lenovo Xiaoxin Pad Pro 12.7 (`TB371FC`) — Audio Technical Reference

This document collects the hardware details, stock firmware/XML evidence, kernel/Device Tree quirks, mixer tables, and diagnostic commands behind the [Audio](Audio-Setup) setup.

---

## 1. Hardware & Driver Summary

| Component | Bus / Interface | Details |
| --- | --- | --- |
| **ADSP / Q6DSP** | GLINK SMEM + APR | `q6core`, `q6afe`, `q6asm`, `q6adm` / `q6routing` (`adsp.mbn`) |
| **4× NXP TFA9894** | `i2c15` (`0x34`–`0x37`) + `PRIMARY_TDM_RX_0` | Driver: [`Goodix-vas/tfa98xx`](https://github.com/Goodix-vas/tfa98xx.git); shared ALSA mixer controls registered under `TFA0` (see Section 2); TLMM GPIO 71 (`spk-id-gpios`) selects `tfa98xx_YC.cnt` (LOW) or `tfa98xx_QS.cnt` (HIGH) |
| **Primary TDM Bus** | `GPIO 138–141` (`pri_mi2s_active`) | 4 slots × 32-bit physical width (`S24_LE` in Q6ADM) at 48 kHz (`6.144 MHz` BCLK), short-sync (`qcom,tdm-sync-mode = <0>`) |
| **WCD9385 Codec** | SoundWire `swr1` (`0,4`) & `swr2` (`0,3`) | Reset on TLMM GPIO 32; `vreg_s4a_1p8` + `vreg_bob` (`1.8 V` micbias rails) |
| **2× Internal Mics** | WCD9385 `AMIC1` & `AMIC5` | `AMIC1` (`MIC BIAS1`) → `ADC1`; `AMIC5` (`MIC BIAS3`) → `ADC4` (`INP5`). LPASS PDM `DMIC0..5` are **not** wired on this board |
| **FSA4480 Switch** | `i2c19` (`0x42`) | USB-C analog audio SBU/D+/D- mux (`fcs,fsa4480`) |

### WCD9385 Identification Proof

`sound/soc/codecs/wcd938x.c` reads `WCD938X_DIGITAL_EFUSE_REG_0` at probe to distinguish `WCD9380` (5 `TX0 MODE` enum items, ending at `ADC_LP`) from `WCD9385` (7 items, adding `ADC_ULP1` and `ADC_ULP2`). Live inspection on the device confirms **`WCD9385`**:

```text
localhost:~ # amixer -c 0 cget name='TX0 MODE'
numid=12,iface=MIXER,name='TX0 MODE'
  ; type=ENUMERATED,access=rw------,values=1,items=7
  ; Item #0 'ADC_INVALID'
  ; Item #1 'ADC_HIFI'
  ; Item #2 'ADC_LO_HIF'
  ; Item #3 'ADC_NORMAL'
  ; Item #4 'ADC_LP'
  ; Item #5 'ADC_ULP1'
  ; Item #6 'ADC_ULP2'
  : values=3
```

### ALSA PCM Device Map

- `hw:0,0`: `MultiMedia1` — Speakers (`PRIMARY_TDM_RX_0`, 4 ch)
- `hw:0,1`: `MultiMedia2` — USB-C analog headphones (`RX_CODEC_DMA_RX_0`, 2 ch; untested without adapter)
- `hw:0,2`: `MultiMedia3` — Internal microphones (`TX_CODEC_DMA_TX_3`, 2 ch)

---

## 2. Speaker Technical Notes (TFA9894 & TDM)

- **Why `PlaybackChannels 4`:** Each TFA9894 reads one TDM slot (`0`–`3`). With `PlaybackChannels 2`, Q6ADM (`NULL_COPP_TOPOLOGY`) only populates slots `0` and `1`, leaving two speakers silent.
- **Why mixer controls are prefixed `TFA0` (and not `TFA0`–`TFA3`):** Although all four amplifiers have `sound-name-prefix = "TFA0"`..`"TFA3"` in `sm8250-lenovo-tb371fc-base.dts`, `sound/soc/codecs/tfa98xx/src/tfa98xx.c` calls `tfa98xx_create_controls()` only when `tfa98xx->tfa->dev_idx == 0` (`0x34`). That registers one shared set of container-wide ALSA controls (`TFA0 TFA Profile`, etc.) governing all four amplifiers as a group. Because `TFA0 TFA Profile` is a tuning-mode enum rather than a power switch, it does not need a `DisableSequence` entry in UCM2 (the amplifiers power down automatically when playback stops via `tfa98xx_mute`).
- **TFA9894 DSP profiles (`TFA0 TFA Profile`):** The container firmware (`tfa98xx_QS.cnt` / `tfa98xx_YC.cnt`) exposes no variable hardware volume control (`min=0, max=0`), only discrete DSP profiles (`music`, `ringtone`, `ringtone_hs`, `voice_nonRotation`, `voip`, `powerdown`, `lowpower`, `mmi`, `lowvolume`, `bypass`).
  - Hardware testing at runtime showed a brief mute when switching profiles, **no audible loudness difference** between `'music'` and `'lowvolume'`, and only `'bypass'` sounded noticeably different.
  - Because the DSP profiles do not provide a reliable hardware volume cap, speaker loudness should be capped in userspace (e.g. `channelmix.max-volume = 0.50` in WirePlumber). You can inspect and test profiles at runtime with:
    ```bash
    # List all available profiles in the loaded .cnt container
    amixer -c 0 cget name='TFA0 TFA Profile'

    # Switch profile and restart playback to evaluate
    amixer -c 0 cset name='TFA0 TFA Profile' 'lowvolume'
    speaker-test -D plughw:0,0 -c 4 -r 48000 -t sine -l 1
    ```
- **Why `PRIMARY_TDM_TX_0` / IV-sense is not required for protection:** Unlike host-DSP smart amps (such as WSA881x), the TFA9894 runs its own CoolFlux DSP internally using the `.cnt` firmware. In stock `/vendor/etc/mixer_paths_qrd.xml` (`OSPINEL-1538`), `PRI_TDM_TX_0` is routed only for `echo-reference-voip` (`AUDIO_REF_EC_UL10 MUX = PRI_TDM_TX_0`), not for speaker protection. `dai@25` (`PRIMARY_TDM_TX_0`) is harmless to keep in `&q6afedai` and stays idle unless a capture DAI link is added for VoIP echo reference or tuning diagnostics.

---

## 3. Microphone Technical Notes (WCD9385 & TX Macro)

### Stock Reference & Why `DMIC0..5` Are Omitted

Stock Android on TB371FC uses **`/vendor/etc/mixer_paths_qrd.xml`** (not `mixer_paths.xml`, which is Qualcomm's generic MTP DMIC template). Both `speaker-mic` (`OSPINEL-881`) and `handset-mic` (`OSPINEL-6335`, `OSPINEL-1246`) in `mixer_paths_qrd.xml` configure two WCD9385 analog ADCs (`ADC0` → `ADC1_MIXER Switch`, and `ADC3` → `ADC4_MIXER Switch` with `ADC4 MUX = INP5`):

```xml
<path name="speaker-mic">
    <ctl name="TX_CDC_DMA_TX_3 Channels" value="Two" />
    <ctl name="TX DEC0 MUX" value="SWR_MIC" />
    <ctl name="TX SMIC MUX0" value="ADC0" />
    <ctl name="TX_AIF1_CAP Mixer DEC0" value="1" />
    <ctl name="TX0 MODE" value="ADC_HIFI" />
    <ctl name="ADC1_MIXER Switch" value="1" />
    <ctl name="TX DEC1 MUX" value="SWR_MIC" />
    <ctl name="TX SMIC MUX1" value="ADC3" />
    <ctl name="TX_AIF1_CAP Mixer DEC1" value="1" />
    <ctl name="TX3 MODE" value="ADC_HIFI" />
    <ctl name="ADC4_MIXER Switch" value="1" />
    <ctl name="ADC4 MUX" value="INP5" />
</path>
```

Paired with the vendor 4.19 DTS `audio-routing` (`"AMIC1", "MIC BIAS1"` and `"AMIC5", "MIC BIAS3"`), this confirms the two internal mics are `AMIC1` and `AMIC5`.

To verify whether LPASS PDM `DMIC0..5` were wired on this board, `TX DMIC0..5` routes were tested with `arecord` and inspected as raw signed 16-bit PCM (`od -An -td2`): `DMIC` capture produced constant/floating values with no audio response, whereas `AMIC1`/`AMIC5` produced live, varying stereo PCM on both channels.

### Mainline 6.12 Capture Quirks & Gain Calibration

- **Do not include `codecs/qcom-lpass/tx-macro/SoundwireMic0EnableSeq.conf`:** That `alsa-ucm-conf` helper sets `TX SMIC MUX0 = SWR_MIC0`, which does not exist in kernel 6.12 (`lpass-tx-macro.c` uses `ADC0..3` / `SWR_DMIC0..7`).
- **Use `DEC0` / `DEC1` (not `DEC2` alone):** On mainline `lpass-tx-macro.c`, enabling only `DEC2` without `DEC0` stalls capture (`pcm_read: Input/output error`).
- **Use `TX0/3 MODE = ADC_NORMAL` (not `ADC_HIFI`):** Although stock `mixer_paths_qrd.xml` uses `ADC_HIFI`, on mainline 6.12 setting `TX0/3 MODE` to `ADC_HIFI` breaks/corrupts the captured audio. Switching `TX0/3 MODE` to `ADC_NORMAL` produces clean audio; changing `DEC0 MODE` between `ADC_DEFAULT` and `ADC_HIGH_PERF` showed no audible difference on the finished DTS (`ADC_DEFAULT` is kept to match `ADC_NORMAL`).
- **Gain calibration:**
  - `ADC1 Volume` / `ADC4 Volume`: `0` (`0 dB`) to `20` (`+30 dB`). Stock `handset-mic` (`6` / `+9 dB`) clips on speech; **`0` (`0 dB`)** is clean.
  - `TX_DEC0 Volume` / `TX_DEC1 Volume`: `0` (`-84 dB`) to `124` (`+40 dB`) in `1 dB` steps (`84` = `0 dB`; stock default is `96` / `+12 dB`).
- **Why `DisableSequence` has fewer entries than `EnableSequence`:** `DisableSequence` only needs to turn off the power-holding switches (`ADC1/4 Switch`, `ADC1/4_MIXER Switch`, `TX_AIF1_CAP Mixer DEC0/1`), clear the SoundWire muxes (`TX SMIC MUX0/1 ZERO`), and set `TX0/3 MODE = ADC_INVALID` to power down the ADCs and `MIC BIAS` rails. Static gain and `ADC4 MUX` settings do not keep hardware powered.

### UCM2 `SectionDevice."Mic"` Mixer Controls

The table below documents the ALSA kcontrols set by `SectionDevice."Mic"` in [Audio Setup](Audio-Setup) — fixed routing/mode switches required to bring up the capture path, plus the user-tunable gain controls (`TX_DEC0/1 Volume`, `ADC1/4 Volume`).

| Control | Value | Purpose / Tunability |
| --- | --- | --- |
| `MultiMedia3 Mixer TX_CODEC_DMA_TX_3` | `1` | Connects DPCM FE `MultiMedia3` to BE `TX_CODEC_DMA_TX_3` (fixed route) |
| `TX DEC0/1 MUX` | `SWR_MIC` | Selects SoundWire mic path from WCD9385 (fixed route) |
| `TX SMIC MUX0` / `TX SMIC MUX1` | `ADC0` / `ADC3` | Routes WCD9385 `ADC1_OUTPUT` (`AMIC1`) and `ADC4_OUTPUT` (`AMIC5`) (fixed route) |
| `TX_AIF1_CAP Mixer DEC0/1` | `1` | Feeds decimators 0 and 1 into `TX_AIF1_CAP` (`tx_macro_tx1`) (fixed route) |
| `TX_DEC0/1 Volume` | `84` | **Tunable** digital gain (`84` = `0 dB`; stock default: `96` / `+12 dB`) |
| `TX0 MODE` / `TX3 MODE` | `ADC_NORMAL` | Powers ADC1 and ADC4 in normal mode (`ADC_HIFI` breaks audio on 6.12) |
| `DEC0 MODE` / `DEC1 MODE` | `ADC_DEFAULT` | Matches `lpass-tx-macro` decimators to `ADC_NORMAL` |
| `ADC4 MUX` | `INP5` | Connects `AMIC5` to `ADC4` (fixed route) |
| `ADC1/4_MIXER Switch`, `ADC1/4 Switch` | `1` | Enables both WCD9385 analog mic channels (fixed switch) |
| `ADC1/4 Volume` | `0` | **Tunable** analog preamp gain (`0` = `0 dB`; `6` / `+9 dB` clips on speech) |

---

## 4. Device Tree & Kernel Quirks

- **Contiguous `&q6asmdai` nodes (`dai@0..2`):** `q6asm-dai.c` does not implement `.of_xlate_dai_name`, so ASoC resolves `<&q6asmdai MSM_FRONTEND_DAI_MULTIMEDIA3>` (`2`) by array index rather than `reg`. Removing `dai@1` leaves only 2 DAIs and causes `snd-sm8250` probe to fail with `-EINVAL: MultiMedia3: error getting cpu dai name`.
- **Shared Primary MI2S / TDM pins (`gpio138`–`gpio141`):** On SM8250 TLMM (`pinctrl-sm8250.c`), `mi2s0_sck/ws/data0/data1` are the only audio mux functions for those pins; ADSP/Q6AFE (`PRIMARY_TDM_RX_0`) selects TDM mode.
- **WCD9385 MBHC jack polarity (`wcd-mbhc-v2.c`):** Mainline defaults `hphl_swh` and `gnd_swh` to `true (1)` when omitted and sets them to `false (0)` when `qcom,hphl-jack-type-normally-closed` and `qcom,ground-jack-type-normally-closed` are present. Keeping both properties matches stock 4.19 (`hphl-swh = <0>`, `gnd-swh = <0>`) and prevents false headset detection (`Impedance detect ramp error, c1=3, x1=0x0` at boot).

---

## 5. Verification & Diagnostic Commands

```bash
# 1. Verify UCM2 card & devices
alsaucm listcards
alsaucm -c Lenovo-TB371FC set _verb HiFi list _devices

# 2. Verify PipeWire / WirePlumber sink & source
wpctl status
wpctl inspect @DEFAULT_AUDIO_SINK@ | grep -E "node.name|audio.channels|audio.position|channelmix"

# 3. Inspect / test TFA9894 DSP profiles at runtime
amixer -c 0 cget name='TFA0 TFA Profile'
amixer -c 0 cset name='TFA0 TFA Profile' 'music'

# 4. Direct ALSA 4-channel speaker test (outside PipeWire)
speaker-test -D plughw:0,0 -c 4 -r 48000 -t sine -l 1

# 5. Direct ALSA stereo microphone capture test (outside PipeWire)
alsaucm -c Lenovo-TB371FC set _verb HiFi set _enadev Mic
arecord -l
arecord -D plughw:0,2 -f S16_LE -r 48000 -c 2 -d 2 /tmp/test_mic.wav
od -An -td2 -j 60000 -N 40 /tmp/test_mic.wav
```
