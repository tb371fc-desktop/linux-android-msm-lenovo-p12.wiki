> [!WARNING]
> **Battery & Charging Precautions (Read Before Daily Use)**
>
> The current mainline battery and charging configuration is **conservatively tuned and considered relatively safe for experienced users**, provided you follow these precautions:
>
> - **Slow, conservatively capped charging (4.30 V / 1.5 A):** Charging is intentionally capped below the battery's rated maximums because automatic thermal throttling and the secondary charge pump are not yet active.
> - **No automatic thermal charge throttling:** The mainline `qcom_smbx` charger driver does not yet throttle charging current when the device gets warm. Avoid heavy workloads or hot environments while charging, and do not raise the current limit without monitoring temperatures.
> - **Kernel does not auto-poweroff at 0%:** Low-battery shutdown is handled by userspace (e.g. `UPower`). Always configure `CriticalPowerAction=PowerOff` (or `Hibernate` if swap/hibernation is working)—**do not leave it on `Sleep` / `HybridSleep`**, and do not leave the tablet unattended on battery in minimal environments without a power daemon.

---

## Hardware & Driver Overview

| Component | Hardware | Mainline Driver / Status |
| --- | --- | --- |
| **Battery Pack** | Lenovo `L21D2P31` (1S2P: 2 parallel cells, 3.87 V nominal, 4.45 V max, 10000 mAh rated / 10200 mAh typical) | Single `simple-battery` node (`battery`) in [`sm8250-lenovo-tb371fc.dts`](../../tree/tb371fc-desktop-linux-6.12/arch/arm64/boot/dts/qcom/sm8250-lenovo-tb371fc.dts) |
| **Fuel Gauge (BMS)** | Mitsumi `MM8013` (I2C `0x55`) | `mitsumi,mm8013` (`drivers/power/supply/mm8013.c`) — working; uses built-in IC configuration (does not read the DT battery node) |
| **Primary Charger** | Qualcomm `PM8150B` (SMB5) | Backported `qcom_smbx` (`drivers/power/supply/qcom_smbx.c`) — working with static limits |
| **Secondary Charge Pump** | Qualcomm `SMB1396` (I2C `0x34`) | Not supported in mainline yet |

The backported `qcom_smbx` driver currently reads only three properties from the `simple-battery` node:
- `constant-charge-voltage-max-microvolt` (preferred float voltage)
- `voltage-max-design-microvolt` (fallback float voltage)
- `constant-charge-current-max-microamp` (fast-charge current limit)

---

## Current Mainline Configuration Summary

| Parameter | Configured Value | Stock / Label Reference | Reason for Current Value |
| --- | --- | --- | --- |
| **Design Capacity** | `10200000` µAh (10200 mAh) | 10200 mAh typical / live sysfs | Matches battery label & stock BMS |
| **Max Design Voltage** | `4450000` µV (4.45 V) | 4.45 V label / `/battery/voltage_max` | Physical pack rating |
| **Charging Voltage Limit** | **`4300000` µV (4.30 V)** | 4.45–4.49 V in DTS/sysfs; ~4.315 V live stop | Matches observed stock 0 mA stop point |
| **Charging Current Limit** | **`1500000` µA (1.5 A)** | 6.0 A DTS max / 3.0 A JEITA & live sysfs | Safe solo PM8150B limit without thermal throttling |
| **Min Design Voltage** | `3400000` µV (3.40 V) | Observed 0% BMS reading | BMS reports `0%` at 3.4 V |
| **Operating / Alert Temp** | `0–45 °C` / `5–40 °C` | `0–50 °C` in 4.19 JEITA tables | Conservatively narrowed (informational) |

---

## 1. Overcharging Protection & the 4.3 V Voltage Cap

Finding the right charging voltage limit was not straightforward because different stock sources report different values:
- Physical battery label (`L21D2P31`): **4.45 V** ("Limited Charge Voltage")
- Vendor 4.19 DTS (`&pm8150b_charger`): `qcom,fv-max-uv = <4490000>`, `qcom,max-voltage-uv = <4490000>`, `qcom,jeita-fv-ranges = <0 500 4450000>`
- Live stock kernel sysfs (captured under TWRP): `/bms/voltage_max = 4480000`, `/battery/voltage_max = 4450000`, `/battery/recharge_soc = 4350`

### Live Stock Kernel Measurements

During actual charging tests under TWRP running the stock 4.19 kernel, current draw dropped to **0 mA at ~4.315 V**, effectively stopping the charge:

```text
/bms/voltage_now:      4315000
/bms/voltage_ocv:      4315000
/bms/current_now:      0
/bms/capacity:         99
/bms/real_capacity:    99

/battery/voltage_now:  4315000
/battery/current_now:  0
/battery/charge_done:  0
/battery/status:       Charging
```

### Mainline Behavior & Decision

- Setting `constant-charge-voltage-max-microvolt = <4300000>` (**4.30 V**) in mainline reproduces the same `0 mA` stop behavior reported by the BMS.
- Raising the limit by a single step to **4.35 V** (`4350000`) caused an additional **~0.5 A** to flow into the battery at ~4.31 V, where the stock kernel drew `0 mA`.
- Although the BMS did not assert `charge_done` or switch out of `Charging` status at 4.315 V, keeping the float voltage capped at **4.30 V** is the safer choice—slightly under-charging a 4.45 V Li-ion pack only trades a small amount of usable capacity for safety and cell longevity until the stock 4.3 V stop behavior is fully understood.

---

## 2. Thermal Safety & the 1.5 A Current Cap

In the vendor 4.19 DTS, fast-charge current is listed as `6000000` µA (6.0 A), while live `/battery/constant_charge_current_max` reported `3000000` µA (3.0 A)—matching `qcom,jeita-fcc-ranges`, which clamps current to 3.0 A across 0–50 °C.

Mainline currently caps `constant-charge-current-max-microamp` at **`1500000` µA (1.5 A)** for two safety reasons:

1. **No secondary charge pump (`SMB1396`):** The stock system splits high-current fast charging across `PM8150B` and the auxiliary `SMB1396` divide-by-2 charge pump. Without `SMB1396`, `PM8150B` carries the entire load alone, and it has not been stress-tested for heat/overload at higher currents.
2. **No thermal throttling (`cooling-maps`) in `qcom_smbx`:** On the stock 4.19 kernel, the `chg-skin-therm-usr` thermal zone (`pm8150l_adc_tm`) defines 7 trip points (`virt_trip0`–`virt_trip6` from 36 °C to 50 °C) mapped to 16 charger cooling states (`batt_cdev0`–`batt_cdev6`) that dynamically step charging current down from 4.0 A to 0.5 A (and PD current from 6.0 A to 2.1 A) as the device heats up. Because `qcom_smbx` does not yet implement a thermal cooling device (`#cooling-cells`) or JEITA runtime current scaling, a conservative static **1.5 A** limit prevents overheating.

---

## 3. Deep Discharge Risk & Low-Battery Shutdown Policy

### Discharge Test Findings

- During discharge testing, the `MM8013` fuel gauge reported **`0%` at `3.4 V`** (`voltage-min-design-microvolt = <3400000>`).
- After reaching `0%`, the device **did not power off automatically**—voltage continued dropping past **3.3 V** and **3.2 V** while the system stayed running.
- While the battery pack's hardware protection circuit (PCM) and PMIC UVLO will eventually cut power as a last resort (~2.8–3.0 V), hitting hard UVLO causes an unclean shutdown (risking filesystem corruption) and stresses the Li-ion cells.

### Why the Kernel Doesn't Power Off Automatically

Mainline Linux policy leaves low-battery shutdown decisions to **userspace** (such as `UPower`), rather than calling `orderly_poweroff()` inside generic fuel-gauge drivers like `mm8013.c`.

> [!CAUTION]
> **Minimal / Headless / Recovery Environments**
>
> If you boot into an initramfs, recovery shell, or minimal Linux rootfs **without** a userspace power daemon (`upowerd`) running, **nothing will shut the tablet down at 0%**. Monitor battery voltage manually or keep it connected to power.

### Recommended UPower Configuration

By default, UPower may select `Sleep` or `HybridSleep` as its critical battery action. On this tablet, **sleeping at critical battery is unsafe**:
- RAM remains powered, so the battery continues draining past 3.4 V.
- Because sleep looks identical to normal idle suspend, it is easy to mistake it for inactivity and press the power button to wake the device back up on an already empty battery.

Instead, configure `/etc/UPower/UPower.conf` to **Hibernate** (saves state to disk and powers off completely, falling back to `PowerOff` if swap/hibernation is unavailable) or **`PowerOff`** directly (recommended while swap/hibernation is not set up):

```ini
UsePercentageForPolicy=true
PercentageLow=15
PercentageCritical=5
PercentageAction=3
CriticalPowerAction=PowerOff
# Or, once swap + hibernation are tested and working:
# CriticalPowerAction=Hibernate
```

- Using **`UsePercentageForPolicy=true`** avoids relying on `TIME_TO_EMPTY_AVG`—in testing, the `mm8013` gauge still reported ~20 minutes of estimated remaining battery life even at `0%` (and may also report `-ENODATA` when the estimate is not ready), which can prevent time-based critical actions from triggering in time.
- Setting **`PercentageAction=3`** leaves enough headroom above 3.4 V to cleanly sync filesystems (or write a hibernation image) before voltage drops steeply.
- Verify the active setting after restarting `upower` with:
  ```bash
  upower --dump | grep -i "critical-action"
  ```