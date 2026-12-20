> [!WARNING]
> **Speaker Volume Precaution:** The 4× NXP TFA9894 smart amplifiers run at very high hardware gain by default. Hardware testing showed **audible speaker clicking at full volume** (a speaker-health concern) and **no noticeable increase in perceived loudness above ~75%**.
>
> **Recommendation:** Cap speaker output at **50%** (`channelmix.max-volume = 0.50` in WirePlumber).

---

## Audio Architecture

Qualcomm's QDSP6 audio stack uses **ALSA Dynamic PCM (DPCM)**, which splits audio into two sides joined at runtime by a DSP matrix router:

- **Frontend DAI Links (`q6asm`, Stream Manager):** Virtual PCM devices exposed to userspace (`MultiMedia1`–`MultiMedia3`).
- **DSP Matrix Router (`q6adm` / `q6routing`):** The central intersection where ALSA mixer switches dynamically connect any frontend stream to any backend hardware port.
- **Backend DAI Links (`q6afe`, Audio Front End):** Physical hardware interfaces (TDM or LPASS SoundWire/DMA). *(Note: Qualcomm names this block "Audio Front End" in ADSP terminology, even though it sits on the **backend** side of ALSA DPCM.)*

### Signal Paths

1. **Speakers (Short TDM Path):**
   `MultiMedia1` (`hw:0,0`) → `q6routing` → `PRIMARY_TDM_RX_0` → Primary TDM (`GPIO 138–141`) → **4× NXP TFA9894** (`i2c15`, onboard CoolFlux DSP) → **4× Speakers**.
2. **Internal Microphones (Longer Capture Path):**
   **2× Analog Mics** (`AMIC1`, `AMIC5`) → **WCD9385** (`MIC BIAS1/3` + `ADC1/4`) → SoundWire TX (`swr2`) → **LPASS TX Macro** (fixed-function hardware decimator/gain block) → `TX_CODEC_DMA_TX_3` → `q6routing` → `MultiMedia3` (`hw:0,2`).
3. **USB-C Analog Headphones (Longer Playback Path + USB-C Switch):**
   `MultiMedia2` (`hw:0,1`) → `q6routing` → `RX_CODEC_DMA_RX_0` → **LPASS RX Macro** (digital interpolator/mixer block) → SoundWire RX (`swr1`) → **WCD9385** (`HPHL`/`HPHR` DAC, no `MIC BIAS`) → **FSA4480** (`i2c19`) → **USB-C Port**.

*(Voice Activation / `vamacro` is omitted below for clarity.)*

### Rendered Diagram



<img width="1344" height="756" alt="audio-architecture" src="https://github.com/user-attachments/assets/7be9eb5a-b5a3-48c0-9e5b-57d450593b0d" />

*(Note: The diagram above labels the codec `WCD9380`; hardware efuse verification confirmed the exact variant on this board is **`WCD9385`** — see [Audio Technical Reference](Audio-Technical-Reference).)*

### ASCII Diagram

```text
  USERSPACE          Q6ASM (Frontend)       Q6ADM (Router)       Q6AFE (Backend)            HARDWARE PATHS
  =========          ================       ==============       ===============            ==============

  PipeWire / ALSA ──▶ MultiMedia1 (4ch) ──┐                   ┌──▶ PRIMARY_TDM_RX_0 ──▶ Primary TDM ──▶ 4× TFA9894 ──▶ 4× Speakers
                      [hw:0,0]            │                   │    (4×32-bit, 48kHz)    (GPIO 138-141)   (onboard DSP)
                                          ▼                   │
  PipeWire / ALSA ──▶ MultiMedia2 (2ch) ──┼──▶ q6routing ─────┼──▶ RX_CODEC_DMA_RX_0 ─▶ RX Macro ─▶ swr1 ─▶ WCD9385 ─▶ FSA4480 ─▶ USB-C
                      [hw:0,1]            ▲   (DSP Matrix /   │                                            (HPHL/R)   (i2c19)
                                          │    UCM2 Switches) │
  PipeWire / ALSA ◀── MultiMedia3 (2ch) ──┘                   └──◀ TX_CODEC_DMA_TX_3 ◀─ TX Macro ◀─ swr2 ◀─ WCD9385 ◀─ 2× Analog Mics
                      [hw:0,2]                                                         (Decimators)      (BIAS+ADC)   (AMIC1, AMIC5)
```

---

## 1. ALSA UCM2 Profile

Because Q6ADM (`q6routing`) starts disconnected, PipeWire receives `-ENODEV` until an ALSA UCM2 profile enables the mixer switches. Each `cset` in the UCM2 profile directly wires a piece of the diagram above:

- **`SectionVerb`:** Closes the DSP matrix switches (`PRIMARY_TDM_RX_0 Audio Mixer MultiMedia1` for speakers, `MultiMedia3 Mixer TX_CODEC_DMA_TX_3` for mics).
- **`SectionDevice."Speaker"`:** Exposes `hw:0,0` as a **4-channel** sink so all four TFA9894 TDM slots (`0`–`3`) receive audio.
- **`SectionDevice."Mic"`:** Powers `MIC BIAS1/3`, enables WCD9385 `ADC1` (`AMIC1`) and `ADC4` (`AMIC5`), and routes them through `TX Macro` decimators `DEC0`/`DEC1` to `hw:0,2`.

### `/usr/share/alsa/ucm2/Qualcomm/sm8250/Lenovo-TB371FC.conf`

```text
Syntax 4

SectionUseCase."HiFi" {
	File "/Qualcomm/sm8250/Lenovo-TB371FC-HiFi.conf"
	Comment "HiFi quality Music."
}
```

### `/usr/share/alsa/ucm2/Qualcomm/sm8250/Lenovo-TB371FC-HiFi.conf`

```text
SectionVerb {
	EnableSequence [
		cset "name='PRIMARY_TDM_RX_0 Audio Mixer MultiMedia1' 1"
		cset "name='MultiMedia3 Mixer TX_CODEC_DMA_TX_3' 1"
	]

	DisableSequence [
		cset "name='PRIMARY_TDM_RX_0 Audio Mixer MultiMedia1' 0"
		cset "name='MultiMedia3 Mixer TX_CODEC_DMA_TX_3' 0"
	]

	Value {
		TQ "HiFi"
	}
}

SectionDevice."Speaker" {
	Comment "Speakers"

	Value {
		PlaybackPriority 100
		PlaybackPCM "hw:${CardId},0"
		PlaybackChannels 4
	}
}

SectionDevice."Mic" {
	Comment "Internal Microphones"

	EnableSequence [
		cset "name='DEC0 MODE' ADC_DEFAULT"
		cset "name='DEC1 MODE' ADC_DEFAULT"
		cset "name='TX DEC0 MUX' SWR_MIC"
		cset "name='TX SMIC MUX0' ADC0"
		cset "name='TX_AIF1_CAP Mixer DEC0' 1"
		cset "name='TX_DEC0 Volume' 84"
		cset "name='TX0 MODE' ADC_NORMAL"
		cset "name='ADC1_MIXER Switch' 1"
		cset "name='ADC1 Switch' 1"
		cset "name='ADC1 Volume' 0"
		cset "name='TX DEC1 MUX' SWR_MIC"
		cset "name='TX SMIC MUX1' ADC3"
		cset "name='TX_AIF1_CAP Mixer DEC1' 1"
		cset "name='TX_DEC1 Volume' 84"
		cset "name='TX3 MODE' ADC_NORMAL"
		cset "name='ADC4 MUX' INP5"
		cset "name='ADC4_MIXER Switch' 1"
		cset "name='ADC4 Switch' 1"
		cset "name='ADC4 Volume' 0"
	]

	DisableSequence [
		cset "name='ADC1_MIXER Switch' 0"
		cset "name='ADC1 Switch' 0"
		cset "name='TX0 MODE' ADC_INVALID"
		cset "name='TX_AIF1_CAP Mixer DEC0' 0"
		cset "name='TX SMIC MUX0' ZERO"
		cset "name='ADC4_MIXER Switch' 0"
		cset "name='ADC4 Switch' 0"
		cset "name='TX3 MODE' ADC_INVALID"
		cset "name='TX_AIF1_CAP Mixer DEC1' 0"
		cset "name='TX SMIC MUX1' ZERO"
	]

	Value {
		CapturePriority 100
		CapturePCM "hw:${CardId},2"
		CaptureChannels 2
	}
}
```

### Symlink into `conf.d/sm8250`

Run from any working directory (relative symlink targets resolve from `conf.d/sm8250/`):

```bash
sudo mkdir -p /usr/share/alsa/ucm2/conf.d/sm8250
sudo ln -sf ../../Qualcomm/sm8250/Lenovo-TB371FC.conf \
	/usr/share/alsa/ucm2/conf.d/sm8250/Lenovo-TB371FC.conf
```

---

## 2. PipeWire & WirePlumber (4-Channel Upmix & 50% Volume Cap)

Standard stereo streams only drive `FL`/`FR` unless PipeWire upmixes them to all four speaker channels (`FL`, `FR`, `RL`, `RR`).

1. **Sink channel layout & 50% volume cap** — create `/etc/wireplumber/wireplumber.conf.d/51-tb371fc-speakers.conf`:

```text
monitor.alsa.rules = [
  {
    matches = [
      {
        node.name = "alsa_output.platform-sound.HiFi__Speaker__sink"
      }
    ]
    actions = {
      update-props = {
        audio.position = [ FL FR RL RR ]
        channelmix.max-volume = 0.50
      }
    }
  }
]
```

2. **Client stream upmixing** — create both:
   - `/etc/pipewire/pipewire-pulse.conf.d/51-upmix.conf`
   - `/etc/pipewire/client.conf.d/51-upmix.conf`

```text
stream.properties = {
    channelmix.upmix = true
    channelmix.upmix-method = simple
}
```

3. **Apply changes** in your user session:

```bash
systemctl --user restart wireplumber pipewire pipewire-pulse
```

---

## Further Technical Details

See [Audio Technical Reference](Audio-Technical-Reference) for mixer control tables, TFA9894 DSP profile details, mainline 6.12 kernel/DT quirks (`ADC_HIFI` distortion, `wcd-mbhc-v2` polarity, contiguous `q6asmdai` nodes), and diagnostic commands.
