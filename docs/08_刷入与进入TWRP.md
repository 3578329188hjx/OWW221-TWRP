# 刷入与进入 TWRP

## 一、进入 recovery 的机制（三条路，最终汇到 ABL 同一个判定点）

**路 A — reboot 参数**
`reboot recovery` → 内核 `reboot()` syscall → `msm-poweroff.c` 把目标字符串写进 Qualcomm 的
**restart_reason**（SMEM）→ 重启后 ABL 读这个 reason，决定 `boot_recovery` 还是 `boot_linux`。

**路 B — 写 BCB 到 misc**
misc 分区偏移 0 是 `struct bootloader_message { char command[32]; char status[32]; char recovery[768]; ... }`。
把 `command` 写成 `"boot-recovery"`，ABL 启动时读到就启动 recovery 分区。这是 AOSP 官方机制。

**路 C — 硬件按键**
ABL 里读 GPIO 的组合键。**这一条无法从固件推断，必须实测。**

路 A 被 OPPO 框架拦了，路 B 通常还能成。两条都不成 = ABL 不把 recovery 当启动目标，
刷了 TWRP 也进不去。

---

## 二、刷之前：用原厂 recovery 当探针（零风险）

不用刷任何东西。**这一步决定整个方案成立不成立，必须先做。**

```sh
adb connect 192.168.1.19:39897

# 记录基线
adb shell getprop ro.boot.bootreason
adb shell getprop sys.boot.reason

# 写 BCB
adb shell su -c 'printf "boot-recovery" | dd of=/dev/block/by-name/misc bs=1 conv=notrunc'
adb shell su -c 'sync'
adb shell su -c 'reboot'
```

盯三件事：

1. 屏幕有没有出现非表盘画面（OPPO recovery 一般是黑底 + 小图标）
2. `adb devices` 状态是不是从 `device` 变成 `recovery` / `sideload`
3. 多久回表盘

| 现象 | 结论 |
| --- | --- |
| 出现 recovery 画面 / adb 变 `recovery` | 通道成立，可以刷 TWRP |
| 直接回表盘，adb 一直 `device` | ABL 忽略 recovery，**本方案作废，别刷** |

回 Android 后**必须再读一次 misc**，这一步比上面还重要：

```sh
adb shell su -c 'dd if=/dev/block/by-name/misc bs=1 count=64 2>/dev/null | od -A d -c | head -5'
```

* `command[32]` 已变全 0 → BCB 被自动清掉了。**万一张 TWRP 起不来，只会失败一次就自动回 Android，风险可控。**
* 仍是 `b o o t - r e c o v e r y` → **危险**。每次开机都会去试 recovery，TWRP 坏了就是无限黑屏，
  而那时你没有 adb 去清它。

顺手把 misc 备份：

```sh
adb shell su -c 'dd if=/dev/block/by-name/misc of=/data/local/tmp/misc_stock.img'
adb pull /data/local/tmp/misc_stock.img
```

BCB 残留时的复位命令（Android 侧）：

```sh
adb shell su -c 'dd if=/dev/zero of=/dev/block/by-name/misc bs=1 count=32 conv=notrunc'
```

---

## 三、刷入

先备份原厂 recovery（两份，电脑 + 云盘 —— `/sdcard` 在失败态读不到，不算备份）：

```sh
adb shell su -c 'dd if=/dev/block/by-name/recovery of=/data/local/tmp/recovery_stock.img bs=1M'
adb pull /data/local/tmp/recovery_stock.img
sha256sum recovery_stock.img     # 应为 ccd40ba3…（见 docs/00）
```

刷：

```sh
adb push recovery.img /data/local/tmp/
adb shell su -c 'sha256sum /data/local/tmp/recovery.img'
adb shell su -c 'dd if=/data/local/tmp/recovery.img of=/dev/block/by-name/recovery bs=1M'
adb shell su -c 'sync'
# 回读校验，务必做
adb shell su -c 'dd if=/dev/block/by-name/recovery of=/data/local/tmp/readback.img bs=1M'
adb shell su -c 'sha256sum /data/local/tmp/readback.img'
```

回读 sha256 必须与你推上去的 `recovery.img` 一致，再重启。

---

## 四、刷完之后怎么进

* `adb reboot recovery`
* `adb shell su -c 'reboot recovery'`
* 写 misc BCB（同第二节）
* 硬件按键（需实测）

TWRP 启动时会自己清 misc 的 BCB，不会累积。

进 TWRP 后的 adb 是**完整 shell**（不是 sideload）：

```sh
adb devices          # 期望 device
adb shell getprop ro.product.device   # 期望 OWW221
adb shell twrp-crypto-check.sh        # /data 解密自检
```

TWRP 内再次进入：Reboot → Recovery。

---

## 五、万一 TWRP 起不来

按严重程度：

1. **ABL 认 BCB 且会清 BCB** → 一次失败后自动回 Android。回来直接重刷原厂 recovery.img（第二节的命令换成 stock 文件）。
2. **ABL 认 BCB 但不自动清** → 每次都进坏的 recovery，形成黑屏循环。
   唯一出路是硬件按键进 fastboot/EDL（本机 locked + EDL 认证失败 = 都没有），
   或者等 ABL 重试上限耗尽。
3. **硬件按键能进 fastboot** → `fastboot flash recovery recovery_stock.img`（若 BL 允许）。

> 结论：**只有第 1 种情况是安全的。** 所以在刷之前，第二节那个"BCB 会不会被自动清"的检查
> 不是可选项——它决定了你有没有退路。
