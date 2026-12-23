# Linux kernel for the Meizu M5s

Linux 4.9.188 for the Meizu M5s (MediaTek MT6753), branch `lineage-20.0-m5s`.
MediaTek calls this platform `mt6735` in the source.

The kernel builds, but it has not been started on a phone yet.

> **Do not flash it yet.** Both configurations select the charger driver of the
> M5c (FAN5405). The M5s has a different charger chip (BQ25890).

## Hardware

| Part | Driver | State |
| --- | --- | --- |
| Display | [ILI9881 Yassy, 720 x 1280](drivers/misc/mediatek/lcm/ili9881_CA_hd720_dsi_vdo_yassy/ili9881_CA_hd720_dsi_vdo_yassy.c) | Builds |
| Storage | [MSDC](drivers/mmc/host/mediatek/ComboA/mt6735/msdc_cust.c) | Builds |
| Touch | [Goodix GT9xx](drivers/input/touchscreen/mediatek/GT9XXTB_hotknot/gt9xx_driver.c) | Builds; phones with a FocalTech panel are not supported |
| GPU | [Mali Midgard r7p0](drivers/misc/mediatek/gpu/gpu_mali/mali_midgard/mali-r7p0) | Builds |
| Wi-Fi and Bluetooth | [CONSYS_6735](drivers/misc/mediatek/connectivity) | Builds |
| Charger | [MT6735 power drivers](drivers/misc/mediatek/power/mt6735) | Wrong chip selected |
| Cameras | [Image sensors](drivers/misc/mediatek/imgsensor) | No sensor selected |
| Audio | [MT6735 audio](sound/soc/mediatek/mt6735) | Not enabled |

## Building

Use the AOSP GCC 4.9 toolchain (`aarch64-linux-android-4.9`).

```sh
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-android- m5s_yassy_defconfig
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-android- -j8 Image.gz-dtb
```

The build appends `m5s_stock.dts`, the device tree of the stock M1612 phone.
`k37mv1_bsp_k49.dts` belongs to the MediaTek reference board and is not used.

A few drivers look for device tree nodes that the stock tree does not have
(`mediatek,sys_cirq`, `mediatek,VENC`, `mediatek,mt6735-mcu_biu`,
`mediatek,mt67xx-rng`, `mediatek,atf_logger`, `mediatek,spm-reserve-memory`),
so they do not start.

## License

GPL version 2, see [COPYING](COPYING). Original authorship and copyright
notices are kept. Firmware and vendor libraries are not included.
