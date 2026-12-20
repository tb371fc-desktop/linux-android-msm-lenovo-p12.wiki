<img width="800" alt="tb371fc-gnome" src="https://github.com/user-attachments/assets/6aea3268-f518-4aa2-9861-3ba68510eeeb" />

<img width="800" alt="Screenshot" src="https://github.com/user-attachments/assets/64ae64fb-105f-4d28-8e8a-7b7e3b4193eb" />

# ⚠️ **Read Before Use**

> [!WARNING]
>
> Battery monitoring (`MM8013`) and charging (`PM8150B` via `qcom_smbx`) are **working and conservatively limited** (`4.30 V` max voltage, `1.5 A` max current), making daily use **relatively safe for experienced users** if you keep three precautions in mind:
> 1. **Charging is intentionally slow and capped** — thermal throttling (`cooling-maps`) and the secondary `SMB1396` charge pump are not yet active, so avoid heavy load/heat while charging.
> 2. **Do not let the battery deep-drain without a power daemon** — the kernel does not auto-poweroff at `0%` (`3.4 V`).
> 3. **Configure UPower to `PowerOff` (or `Hibernate`)** — change `CriticalPowerAction` from `Sleep`/`HybridSleep` to `PowerOff` (or `Hibernate` if swap is configured) in `/etc/UPower/UPower.conf` so the tablet does not keep draining in RAM sleep.
>
> See [Battery, Charging & Power Safety](./Battery,-Charging-&-Power-Safety) for full test data and configuration details.

> [!WARNING]
> **Speaker Volume Precaution:** The 4× TFA9894 amplifiers run at very high hardware gain by default (audible speaker clicking at full volume and little perceived loudness gain above ~75%). Cap speaker output at **50%** in WirePlumber — see the [Audio Setup](Audio-Setup) guide for details.

# Overview

The main 6.12 kernel branch:
* [tb371fc-desktop-linux-6.12](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commits/tb371fc-desktop-linux-6.12) 

Also, this repository contains three deprecated branches for 4.19 kernel:

* [tb-q706f](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commits/tb-q706f)  -- the kernel from the original `tb-q706f_opensource_tb-q706f_s410005_220715_row` archive downloaded from the Lenovo Open Source Portal. It has no other modifications.
* [tb371fc](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commits/tb371fc) -- the patches on top of the `tb-q706f` branch primarily made to experiment with launching original Android. It contains the driver for the Novatek display and fixes for building and running. See the git commits history for details.
* [tb371fc-desktop-linux](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commits/tb371fc-desktop-linux) -- the patches on top of the `tb371fc` branch to run a desktop version of Linux.

# Serial Port access using USB Serial Gadget Configuration
The rootfs of your system must be modified to launch the specific SystemD units. See the details in the [Commit c2adf4b](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commit/c2adf4b4886653a01c1f6b210ed8e2b667830bd1)
