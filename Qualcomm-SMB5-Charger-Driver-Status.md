Note: This charger bring-up summary was created with AI assistance :robot: .

## Overview

This kernel branch (`tb371fc-desktop-linux-6.12`) enables battery charging on Qualcomm **SMB5** charger hardware (such as the **PM8150B** PMIC, and **PM7250B** via its PM8150B fallback) using the `qcom_smbx` driver (`CONFIG_CHARGER_QCOM_SMB2`).

## Why Backporting Is Required on Linux 6.12

In upstream Linux **6.12**, the Qualcomm SPMI charger driver (`drivers/power/supply/qcom_pmi8998_charger.c`) only supports the older **SMB2** generation (`qcom,pmi8998-charger` and `qcom,pm660-charger`). It does not support SMB5 PMICs (`qcom,pm8150b-charger` / `qcom,pm7250b-charger`), and it predates the driver rename to `qcom_smbx.c` along with a series of subsequent fixes (wake-IRQ cleanup, float-voltage validation, watchdog base addressing, battery health fault decoding, and charger state-change notifications).

## Upstream Status

The driver stack in this branch is reconstructed purely from upstream commits and mailing-list patches (tagged with standard `UPSTREAM:`, `BACKPORT:`, `FROMGIT:`, and `FROMLIST:` prefixes in the git history):

1. **Mainline Linux (post-6.12 through 7.4)**
   - The driver was renamed from `qcom_pmi8998_charger` to `qcom_smbx` in preparation for SMB5 support and received core bug fixes and binding updates.
2. **Maintainer Tree (`linux-power-supply.git`, `for-next` — expected in ~Linux 7.5)**
   - Additional fixes are already queued in Sebastian Reichel's [linux-power-supply.git](https://git.kernel.org/pub/scm/linux/kernel/git/sre/linux-power-supply.git/) (`for-next` branch) for the upcoming merge window, including optional `chg-state-change` interrupt support (dt-bindings + driver) and avoiding a power-supply dereference race during registration.
3. **Mailing List (`FROMLIST` — not yet merged upstream)**
   - SMB5 hardware support itself is applied from the unmerged **v4** patch series on `linux-pm`:
     - **Series**: `[PATCH v4 0/2] power: supply: qcom_smbx: add SMB5 support` ([lore.kernel.org thread](https://lore.kernel.org/linux-pm/20260820-submit-qcom-smbx-send-v1-v4-0-818dabb2771e@snyders.xyz/))
     - **Patch 1/2**: [`dt-bindings: power: supply: qcom,pmi8998-charger: add SMB5 PMICs`](https://lore.kernel.org/linux-pm/20260820-submit-qcom-smbx-send-v1-v4-1-818dabb2771e@snyders.xyz/)
     - **Patch 2/2**: [`power: supply: qcom_smbx: add SMB5 support`](https://lore.kernel.org/linux-pm/20260820-submit-qcom-smbx-send-v1-v4-2-818dabb2771e@snyders.xyz/)

## Linux 6.12 Backport Notes

To keep the driver compatible with Linux 6.12 without pulling in unrelated post-6.12 subsystem changes, only minimal API backports were made:

- **Wakeup / wake-IRQ teardown**: Linux 6.12 lacks `devm_device_init_wakeup()` and `devm_pm_set_wake_irq()`. These are backported using `device_init_wakeup()` and `dev_pm_set_wake_irq()` with a `devm_add_action_or_reset()` cleanup helper (`smb_disable_wakeup()`).
- **Power-supply init callback**: Linux 6.12's `struct power_supply_desc` does not yet provide a `.init` callback. Instead, `smb_power_supply_init()` is invoked directly in `smb_probe()` immediately after `devm_power_supply_register()`.
- **Omitted tree-wide sweeps**: Unrelated post-6.12 multi-file cleanups (such as `MODULE_IMPORT_NS("IIO_CONSUMER")`, `supply_config.of_node` → `fwnode`, and `%pe` format conversions) were intentionally excluded so the commits apply cleanly on 6.12.
- **Minor context merges**: Small context adjustments were resolved around `Kconfig`, `smb_init_seq`, and `smb_probe()` to combine `for-next` changes (`CHARGING_ENABLE_CMD` ordering and `chg-state-change` IRQ) with the v4 SMB5 series.

## Current Hardware Status

- **Verified working**: Boot-time SMB5 initialization and charge-limit programming (`float` voltage, fast-charge current, input current limit), USB 2.0 SDP charging, and USB-A DCP wall charging.
- **Known limitation**: USB-C to USB-C (PD) charging negotiation/current-limit handling is not yet addressed in this driver stack and remains separate work.