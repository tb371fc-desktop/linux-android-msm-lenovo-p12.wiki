<img width="800" alt="tb371fc-gnome" src="https://github.com/user-attachments/assets/6aea3268-f518-4aa2-9861-3ba68510eeeb" />
<img width="800" alt="Screenshot From 2026-11-08 14-58-34" src="https://github.com/user-attachments/assets/c88af9a3-b08b-4250-a41f-7ceeb440bcb4" />

# Overview

The main 6.12 kernel branch:
* [tb371fc-desktop-linux-6.12](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commits/tb371fc-desktop-linux-6.12) 

Also, this repository contains three deprecated branches for 4.19 kernel:

* [tb-q706f](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commits/tb-q706f)  -- the kernel from the original `tb-q706f_opensource_tb-q706f_s410005_220715_row` archive downloaded from the Lenovo Open Source Portal. It has no other modifications.
* [tb371fc](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commits/tb371fc) -- the patches on top of the `tb-q706f` branch primarily made to experiment with launching original Android. It contains the driver for the Novatek display and fixes for building and running. See the git commits history for details.
* [tb371fc-desktop-linux](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commits/tb371fc-desktop-linux) -- the patches on top of the `tb371fc` branch to run a desktop version of Linux.

# Serial Port access using USB Serial Gadget Configuration
The rootfs of your system must be modified to launch the specific SystemD units. See the details in the [Commit c2adf4b](https://github.com/tb371fc-desktop/linux-android-msm-lenovo-p12/commit/c2adf4b4886653a01c1f6b210ed8e2b667830bd1)
