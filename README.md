# OPPO Watch 4 Pro (OWW221) — TWRP 设备树

由 [Stvev25/OWW231-TWRP](https://github.com/Stvev25/OWW231-TWRP) 移植（源提交 `07d1b36a`）。
平台同为 Qualcomm **monaco**（SDW4100 class），纯 32 位 arm、A-only、super 动态分区。

**为什么能直接搬**：本机 recovery.img 里拆出的 `dtb.img` 与 `dtbo.img` 与源树
**逐字节相同**（md5 `f0d434a1…` / `3305007…`），cmdline、boot 头参数、原厂 fstab 也全部一致。
唯一不同的是内核 `zImage`（14,209,776 vs 14,212,272）和机型属性。
→ 这是"移植设备树"，不是"移植镜像"。详见 `docs/00_移植记录.md`。

| 项 | 值 |
| --- | --- |
| 机型 | OPPO Watch 4 Pro |
| 设备代号 | OWW221（"eta"） |
| 固件基线 | ColorOS Watch A.291（`OWW221_11.A.291_2910_202610092015`） |
| fingerprint | `OPPO/OWW221/OWW221:11/RKQ1.220916.001.11_A.291.261009204239/01:user/release-keys` |
| hardware id | XH907（`ro.separate.soft=22907`） |
| SoC | 骁龙 W5+ Gen 1（monaco，四核 A53 1.7GHz，Adreno 702） |
| 屏幕 | 1.91" LTPO AMOLED，**378×496 方形**，326ppi，density 320 |
| 内核 | 32-bit ARM zImage，取自本机 recovery.img（md5 `33c8bab3…`） |
| 动态分区组 | qti_dynamic_partitions：system / system_ext / vendor / product |
| 分区 | boot 32 MiB / recovery 64 MiB / cache 256 MiB（沿用同平台值，待 GPT 核对） |

## 编译

本地：

```bash
repo init --depth=1 -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-11
repo sync -j8
mkdir -p device/oppo && cp -a <本仓库> device/oppo/OWW221
source build/envsetup.sh && lunch twrp_OWW221-eng && m recoveryimage
```

产物 `out/target/product/OWW221/recovery.img`。

**推荐走 CI**（不用本地搭环境）：仓库自带 `.github/workflows/build.yml`，
fork 后手动触发即可，产物在 artifact `twrp-OWW221-<run_number>`。

## 刷入

**先读 `docs/08_刷入与进入TWRP.md` 第二节**——用原厂 recovery 当探针验证 ABL 是否认 recovery 分区，
这一步决定方案成不成立，且零风险。

```sh
adb push recovery.img /data/local/tmp/
adb shell su -c 'dd if=/data/local/tmp/recovery.img of=/dev/block/by-name/recovery bs=1M'
adb shell su -c 'sync'
adb reboot recovery
```

## 进入方式

* `adb reboot recovery`
* 写 misc 的 BCB：`printf "boot-recovery" | dd of=/dev/block/by-name/misc bs=1 conv=notrunc`
* 硬件按键（需实测，这是**唯一**的救砖通道）

## /data 解密（纯 FBE）

本机 `/data` 是 **file-based encryption**，原厂 fstab 的 `/data` 只有
`fileencryption=aes-256-xts:aes-256-cts:v2+emmc_optimized+wrappedkey_v0`，
**没有** `metadata_encryption=` / `keydirectory=`。所以：

- `BoardConfig.mk` 打开 `TW_INCLUDE_CRYPTO` + `TW_INCLUDE_CRYPTO_FBE`；
- 两个 fstab 的 `/data` 只带 `fileencryption=`（twrp.fstab 额外带 `keydirectory=`，
  因为 TWRP 的 `Set_FBE_Status()` 只有 Key_Directory 非空时才把 Is_FBE 置 1）；
- 补进 qseecomd / qseecom@1.0 / keymaster@4.1 / gatekeeper@1.0 及其依赖。

`android.hardware.keymaster@3.0.so`（32 位）**已补**：`prebuilt/system/lib/` 里已有（md5 `99b20ead…`，本机 `/system/lib` 原版），并已加入 `device.mk` 的 `PRODUCT_COPY_FILES`（见 `docs/09_审核修正_2026-12-23.md`）。

进 TWRP 后跑 `twrp-crypto-check.sh` 自检。

## 目录

```
BoardConfig.mk                          # boot 头、分区、TW_* 开关
device.mk / twrp_OWW221.mk              # product 配置
recovery/root/init.recovery.qcom.rc     # /dev/block 链接、UDC 名兜底、SELinux permissive
recovery/root/system/etc/twrp.fstab     # TWRP 挂载表
recovery/root/system/etc/recovery.fstab # init + fastbootd 用（fs_mgr 格式）
recovery/root/system/bin/fix-bcb.sh     # 清 misc 的 BCB（防"重启又进 TWRP"）
recovery/root/system/bin/rebootedl.sh   # EDL 兜底
recovery/root/system/bin/postrecoveryboot.sh  # 防原厂 OTA 把 recovery 还原
recovery/root/system/bin/twrp-crypto-check.sh # /data 解密自检
recovery/root/system/bin/twrp-log-saver.sh    # adb 起不来时把 log 落到 userdata
system/bin/mcuupdater_help              # MCU 速查
prebuilt/                               # 本机 zImage / dtb / recovery_dtbo + crypto blobs
patches/                                # 4 个针对 TWRP 源码的 crypto 补丁
docs/                                   # 00 移植记录 / 01 镜像头 / 02 属性 / 03 原厂 fstab
                                        # 05 验证清单 / 06 解密 / 07 崩溃定位 / 08 刷入与进入
.github/workflows/build.yml             # 云编译（手动触发）
```

## 与源树（OWW231）的差异

只改了 7 处，全部记录在 `docs/00_移植记录.md`。核心三条：

1. `prebuilt/zImage` 换成 OWW221 自己的
2. `TW_ROUND_SCREEN := false`（378×496 方形）
3. fingerprint / `ro.product.*` / hardware id 换成 OWW221
