# Overview

This repository contains three main branches:

* [tb-q706f](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commits/tb-q706f) -- the kernel from the original `tb-q706f_opensource_tb-q706f_s410005_220715_row` archive downloaded from the Lenovo Open Source Portal. It has no other modifications.
* [tb371fc](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commits/tb371fc) -- the patches on top of the `tb-q706f` branch primarily made to experiment with launching original Android. It contains the driver for the Novatek display and fixes for building and running. See the git commits history for details.
* [tb371fc-desktop-linux](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commits/tb371fc-desktop-linux) -- the patches on top of the `tb371fc` branch to run a desktop version of Linux.

# Devicetree

Use [lenovo-tb371fc.dts](https://github.com/tb371fc-desktop/devicetree/blob/tb371fc/qcom/lenovo-tb371fc.dts) which was extracted from the original `boot.img` DTB and cleaned against the `kona-v2.1.dtsi` base. As a result, the file contains only the diff.

# Building kernel

1. Download `Open Source Code for Tab P12 Pro (Lenovo TB-Q706F)` from [Lenovo Open Source Portal](https://support.lenovo.com/us/en/solutions/HT511330)

2. Extract into `~/tb-q706f_opensource_tb-q706f_s410005_220715_row`

3. Use the next commands:

```sh
export TB_Q706F_OPENSOURCE=~/tb-q706f_opensource_tb-q706f_s410005_220715_row
export PATH="$TB_Q706F_OPENSOURCE/prebuilts/clang/host/linux-x86/clang-r353983c/bin:$PATH"
export PATH="$TB_Q706F_OPENSOURCE/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin:$PATH"

make -j16 V=1 O=out CROSS_COMPILE=aarch64-linux-android- CLANG_TRIPLE=aarch64-linux-gnu- ARCH=arm64 CC="ccache clang-9" vendor/tb371fc_defconfig
make -j16 V=1 O=out CROSS_COMPILE=aarch64-linux-android- CLANG_TRIPLE=aarch64-linux-gnu- ARCH=arm64 CC="ccache clang-9" LD=aarch64-linux-android-ld.bfd
```

4. The built kernel will be in `out/arch/arm64/boot/Image`

## Kernel cmdline

Note `/dev/sda6` partition set for root. It is the `super` partition. Put system's rootfs there.

```
rdinit=/usr/lib/systemd/systemd root=/dev/sda6 systemd.journald.forward_to_console=1 systemd.journald.max_level_console=info enforcing=0 video=Virtual-1:d msm_drm.sdecustom=0
```

# Required DTS modifications

## Boot log using framebuffer

```
/ {
	aliases {
			display0 = "/soc/qcom,mdss_mdp@ae00000/qcom,mdss_dsi_panel_spinel_tianma_nt36532_dsc_3k_video";
	};

	chosen {
		stdout-path = "display0";
		ranges;

		#address-cells = <1>;
    	#size-cells = <1>;

		framebuffer0: framebuffer@9c000000 {
			compatible = "simple-framebuffer";
			reg = <0x9c000000 0x2300000>;
			width = <2944>;
			height = <1840>;
			stride = <(2944 * 4)>;
			format = "a8r8g8b8";
            status = "okay";

    		display = "/soc/qcom,mdss_mdp@ae00000/qcom,mdss_dsi_panel_spinel_tianma_nt36532_dsc_3k_video";
		};
	};
```

## Parallel Source Surface Processor Pipes (SSPP)

The kernel is patched to let Snapdragon Display Engine use two SSPP in parallel with the one DRM plane. To activate the setting, DTS must be containing `linewidth` options. See the details in the [Commit 5fb44a3
](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commit/5fb44a3ff9b09e2242954a8317acfc81b11242ac)

Without this setting, DRM plane can be activated only for the half of screen. Experiment with full-screen DRM plane `modetest -s 29:2944x1840x60x375888vid` and half-screen `modetest -s 29:2944x1840x60x375888vid -P 67@105:1472x1840`.


```
/ {
	soc {
		qcom,mdss_mdp@ae00000 {
			qcom,sde-sspp-linewidth = <0x758>;
			qcom,sde-limits {
				qcom,sde-linewidth-limits {
					qcom,sde-limit-values = <0x01 0x758 0x05 0xa00 0x02 0x1000 0x09 0x440>;
				};
			};
		};
	};
};
```

# Serial Port access using USB Serial Gadget Configuration
The rootfs of your system must be modified to launch the specific SystemD units. See the details in the [Commit c2adf4b](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commit/c2adf4b4886653a01c1f6b210ed8e2b667830bd1)

# Issues
* Display image refreshing is buggy, looks like it skips frames sometimes making it barely usable
* Gnome Mutter is not loading expecting Kernel Mode Setting (KMS) Universal Planes API which is not available on current MSM DRM driver