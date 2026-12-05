## Overview

During kernel bring-up on this device, several built-in (`=y`) drivers fail to probe properly at early boot because they require firmware binaries from `/lib/firmware` before the root filesystem is mounted:

- **Venus VPU** (`qcom-venus` / `aa00000.video-codec`)
- **Touchscreen** (`NVT-ts` / `spi14.0`)
- **Wi-Fi** (`ath11k_pci` / `0000:01:00.0`)
- **Bluetooth** (`hci_uart_qca` / `serial0-0`)

### Why drivers are built-in (`=y`) instead of modules (`=m`)

Building these drivers as loadable kernel modules (`=m`) or bundling firmware into the initramfs would normally solve the load-order issue. However, during active kernel development and device bring-up, using modules requires extra steps to rebuild and update the rootfs/system image or initramfs whenever a driver changes.

Keeping drivers built-in and re-binding them via a `systemd` oneshot unit after `local-fs.target` allows fast kernel-only iteration while remaining reliable in daily use.

---

## Additional Hardware Quirks Handled

### 1. DRM Split-Panel Initialization (`modetest`)
Before Wayland / the display manager (`display-manager-legacy.service`) grabs the full `2944x1840@120Hz` screen, `modetest` is used to briefly configure an overlay plane on the right half (`1472x1840+1472+0`). Without this pre-initialization, the right half of the panel displays garbage once the compositor starts.

### 2. Bluetooth Public Address (`btmgmt`)
After `hci_uart_qca` binds, it downloads QCA firmware asynchronously over UART before registering `hci0` with the kernel's BlueZ `mgmt` interface. A short retry loop waits for `hci0` to become valid (`btmgmt` stops returning `0x11 Invalid Index`) and sets a public BD_ADDR before `bluetooth.service` starts.

---

## Setup

### 1. Create `/usr/local/sbin/tb371fc-late-init.sh`

All five subsystems are independent and run in parallel, completing in ~2 seconds:

```bash
#!/bin/bash
set -euo pipefail

mount -o remount,rw /

rebind() {
    local driver_dir="$1" dev="$2"
    if [ -e "${driver_dir}/${dev}" ]; then
        echo "$dev" > "${driver_dir}/unbind" || true
    fi
    echo "$dev" > "${driver_dir}/bind"
}

# 1. DRM: initialize right half of the display before Wayland starts
(
    timeout 1 modetest -M msm -s 33:#0 -P 40@88:1472x1840+1472+0 || true
) &

# 2. Venus VPU
rebind /sys/bus/platform/drivers/qcom-venus "aa00000.video-codec" &

# 3. Touchscreen
rebind /sys/bus/spi/drivers/NVT-ts "spi14.0" &

# 4. Wi-Fi (NetworkManager picks up wlan0 via udev once QMI/firmware finishes)
rebind /sys/bus/pci/drivers/ath11k_pci "0000:01:00.0" &

# 5. Bluetooth (retry until QCA firmware finishes loading and hci0 is registered)
(
    rebind /sys/bus/serial/drivers/hci_uart_qca "serial0-0"
    ok=0
    for _ in $(seq 1 5); do
        if btmgmt --index 0 public-addr 00:11:22:33:44:55; then
            ok=1
            break
        fi
        sleep 0.5
    done
    [ "$ok" -eq 1 ] || btmgmt --index 0 public-addr 00:11:22:33:44:55
) &

wait
```

Make it executable:

```bash
chmod +x /usr/local/sbin/tb371fc-late-init.sh
```

### 2. Create `/etc/systemd/system/tb371fc-late-init.service`

```ini
[Unit]
Description=Re-bind devices after root filesystem and firmware are ready
After=local-fs.target systemd-remount-fs.service
Wants=local-fs.target
Before=NetworkManager.service bluetooth.service display-manager-legacy.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/sbin/tb371fc-late-init.sh

[Install]
WantedBy=multi-user.target
```

### 3. Enable and Verify

```bash
systemctl daemon-reload
systemctl enable tb371fc-late-init.service
```

Check the boot log:

```bash
journalctl -u tb371fc-late-init.service -b
```