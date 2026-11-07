## USB Serial Gadget Configuration

To get access to a device's shell, you can add a systemd unit that exposes the shell over USB. Once the USB cable is plugged in, it will expose the `/dev/ttyACM0` device; connecting to it will open the login console. Below is the `/etc/systemd/system/usb-serial-gadget.service` systemd unit that enables this functionality. It is a bit messy, but it is battle-tested.

```ini

[Unit]
Description=USB Serial Gadget Configuration
# Start after basic system initialization and the usb-gadget target is reached
After=usb-gadget.target
# Require the usb-gadget.target so it only runs when UDC is available
Requires=usb-gadget.target

[Service]
Type=oneshot
RemainAfterExit=yes

# ExecStartPre=/bin/sh -c '/bin/ls -l /sys/class/udc/ 1>&2'

ExecStartPre=/bin/mkdir -p /sys/kernel/config/usb_gadget/g1
ExecStartPre=/bin/echo 0x1d6b > /sys/kernel/config/usb_gadget/g1/idVendor
ExecStartPre=/bin/echo 0x0104 > /sys/kernel/config/usb_gadget/g1/idProduct

ExecStartPre=/bin/mkdir -p /sys/kernel/config/usb_gadget/g1/strings/0x409
ExecStartPre=/bin/echo "yoursuperuniqueid" > /sys/kernel/config/usb_gadget/g1/strings/0x409/serialnumber
ExecStartPre=/bin/echo "YourManufacturer" > /sys/kernel/config/usb_gadget/g1/strings/0x409/manufacturer
ExecStartPre=/bin/echo "SerialGadget" > /sys/kernel/config/usb_gadget/g1/strings/0x409/product

ExecStartPre=/bin/mkdir -p /sys/kernel/config/usb_gadget/g1/functions/acm.usb0

ExecStartPre=/bin/mkdir -p /sys/kernel/config/usb_gadget/g1/configs/c1.1/strings/0x409
ExecStartPre=/bin/echo "Conf 1" > /sys/kernel/config/usb_gadget/g1/configs/c1.1/strings/0x409/configuration

#ExecStartPre=/bin/ln -s /sys/kernel/config/usb_gadget/g1/functions/acm.usb0 /sys/kernel/config/usb_gadget/g1/configs/c1.1
#ExecStartPre=/bin/sh -c 'echo "acm.usb0" >> /sys/kernel/config/usb_gadget/g1/configs/c1.1/functions'

#ExecStartPre=/bin/mkdir /sys/kernel/config/usb_gadget/g1/functions/acm.usb0
ExecStartPre=/bin/ln -s /sys/kernel/config/usb_gadget/g1/functions/acm.usb0 /sys/kernel/config/usb_gadget/g1/configs/c1.1

# Enable the gadget by writing the UDC name (find yours in /sys/class/udc)
# ExecStart=/bin/sh -c 'echo <UDC_NAME> > /sys/kernel/config/usb_gadget/g1/UDC'

# Dynamic UDC Detection:
#ExecStart=/bin/sh -c 'echo $(ls /sys/class/udc/) > /sys/kernel/config/usb_gadget/g1/UDC'

#ExecStart=/bin/echo dwc3.0 > /sys/kernel/config/usb_gadget/g1/UDC
ExecStart=/bin/sh -c 'UDC_NAME=$(/bin/ls /sys/class/udc/ | /usr/bin/head -n 1); /bin/echo "$UDC_NAME" > /sys/kernel/config/usb_gadget/g1/UDC'

ExecStop=/bin/sh -c 'echo "" > /sys/kernel/config/usb_gadget/g1/UDC'
ExecStopPost=/bin/rmdir /sys/kernel/config/usb_gadget/g1/configs/c1.1/strings/0x409
ExecStopPost=/bin/rmdir /sys/kernel/config/usb_gadget/g1/configs/c1.1
ExecStopPost=/bin/rmdir /sys/kernel/config/usb_gadget/g1/functions/acm.usb0
ExecStopPost=/bin/rmdir /sys/kernel/config/usb_gadget/g1/strings/0x409
ExecStopPost=/bin/rmdir /sys/kernel/config/usb_gadget/g1

[Install]
WantedBy=usb-gadget.target
```

## Touchscreen firmware

The original 4.19 kernel driver included modifications to the upstream touchpad driver to dynamically select the firmware based on the state of the GPIO 82 pin:

```c
if (gpio_82 == 0) {
    BOOT_UPDATE_FIRMWARE_NAME = "novatek_ts_fw_boe_6.bin";
    <...>
} else if (gpio_82 == 1) {
    BOOT_UPDATE_FIRMWARE_NAME = "novatek_ts_tm_fw_6.bin";
    <...>
}
```

As a result, it expects to find either `novatek_ts_fw_boe_6.bin` or `novatek_ts_tm_fw_6.bin` in `/lib/firmware/`.

In contrast, the current 6.19 driver remains more generic, defaulting `BOOT_UPDATE_FIRMWARE_NAME` to `novatek_ts_fw.bin`.

To maintain compatibility with this setup, place the appropriate firmware file (`novatek_ts_fw_boe_6.bin` or `novatek_ts_tm_fw_6.bin`) into `/lib/firmware/` and create a symlink named `novatek_ts_fw.bin` pointing to it.

## Useful Touchscreen Configurations

### hwdb (Axis Overrides)

*/etc/udev/hwdb.d/99-nvt-pen.hwdb*
```
# NVTCapacitiveTouchScreen Axis Overrides
evdev:name:NVTCapacitiveTouchScreen:*
 EVDEV_ABS_00=0:18400:10
 EVDEV_ABS_01=0:29440:10
 EVDEV_ABS_35=0:18400:10
 EVDEV_ABS_36=0:29440:10
```

### udev (Touchscreen Rotation)

*/etc/udev/rules.d/99-touchscreen-rotation.rules*
```
ACTION=="add|change", SUBSYSTEM=="input", ATTRS{name}=="NVTCapacitiveTouchScreen", ENV{LIBINPUT_CALIBRATION_MATRIX}="0 1 0 -1 0 1"
```