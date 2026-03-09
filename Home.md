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
