# K40 (alioth) · Droidspaces 自建内核 · 操作手册

> 目标：给 HyperOS 4.0 / Android 17 的 Redmi K40 编一颗带 Droidspaces 所需 namespace 的内核。
> 内核基线：`4.19.325-cip130-st14-aptusitu-perf`（非 GKI，**不用 kABI 补丁**）
> 源码：`AstideLabs/android_kernel_xiaomi_sm8250` @ `android17-aptusitu`
> 已确认：该分支 `arch/arm64/configs/vendor/xiaomi/sm8250-common.config` 里写着 `CONFIG_LOCALVERSION="-aptusitu-perf"`，与现役内核串一致。

---

## 0. 已知现状（2026-12-14 实测）

| 项 | 值 |
|---|---|
| 设备 | M2012K11AC / alioth / Redmi K40 |
| 系统 | HyperOS 4.0.0.9.XKHCNXM（Android 17 / SDK 37），vendor 指纹 alioth Android 13 |
| 内核 | 4.19.325-cip130-st14-aptusitu-perf-gc0fd5eb8c999（2026-04-17 构建，ZyC clang 15.0.7） |
| Root | Magisk 31.1:R（31100），`verifiedbootstate=orange`，SELinux **Permissive** |
| 槽位 | 当前 `slot_suffix=_a` |
| boot 分区 | 192MB（201326592 B）→ `boot_a = /dev/block/sde12` |
| 现有模块 | `/vendor/lib/modules` 46 个预编译 .ko（多为 audio），**当前 lsmod = 0**，无 CRC 失配记录 |
| 救砖备份 | `/sdcard/k40-boot-backup-20261214/` + PC `C:\Users\12042\k40-boot-backup-20261214\`（boot_a/boot_b/vbmeta_a/config.gz，MD5 已核） |

缺的 8 项（现役内核实测）：`PID_NS / IPC_NS / USER_NS / SYSVIPC / POSIX_MQUEUE / DEVTMPFS / CGROUP_PIDS / CGROUP_DEVICE`

---

## 1. 一键编译（GitHub Actions）

1. Fork `AstideLabs/android_kernel_xiaomi_sm8250` 到自己的账号（**只留 `android17-aptusitu` 分支**即可）。
2. 把本目录的 `configs/alioth-droidspaces.config` 和 `.github/workflows/build.yml` 提交上去。
3. Actions → `build-alioth-droidspaces` → Run workflow。
4. 约 20~40 分钟，产物 `alioth-droidspaces-kernel`：
   - `alioth-droidspaces-anykernel3.zip`（有 TWRP 就用这个）
   - `Image.gz` / `Image`（裸内核，给下面第 2 步用）
   - `final.config`（编译后真实 config，留档 + 复核）

CI 里第 5 步会**硬校验**必需项，缺一个直接红叉，不会白等 40 分钟。

---

## 2. 刷入（没有 TWRP 的做法：本机 repack，复用你现有的 Magisk ramdisk）

> 原理：把你**现在这份** `boot_a.img`（已经是 Magisk patch 过的）解包，只换里面的 kernel，再打回去。这样 root 不丢、ramdisk 不动。

```bash
# 0) 把 Image.gz 传到手机（或直接 adb push）
adb push Image.gz /sdcard/k40-boot-backup-20261214/new-Image.gz

# 1) 进 root
adb shell
su

# 2) 确认 magiskboot 在
ls -l /data/adb/magisk/magiskboot

# 3) 解包现有 boot
cd /sdcard/k40-boot-backup-20261214
cp boot_a.img work.img
/data/adb/magisk/magiskboot unpack work.img
#   输出里会列出解出来的文件（kernel / ramdisk.cpio / dtb ...），看清哪个是 kernel

# 4) 换 kernel（名字以上一步输出为准）
mv kernel kernel.orig
/data/adb/magisk/magiskboot decompress new-Image.gz kernel
ls -l kernel kernel.orig

# 5) 重新打包
/data/adb/magisk/magiskboot repack work.img new-boot.img
ls -l new-boot.img

# 6) 写回 boot_a（★ 确认槽位是 _a，别写错）
getprop ro.boot.slot_suffix      # 必须显示 _a
dd if=new-boot.img of=/dev/block/by-name/boot_a bs=4M
sync
reboot
```

**不想用 dd 就用 fastboot**（更稳）：把 `new-boot.img` 拉回 PC，`adb reboot bootloader` 后
```
fastboot flash boot new-boot.img
fastboot reboot
```

---

## 3. 回滚（万一不开机）

黑屏/循环 → 电源+音量下 进 fastboot：

```
fastboot flash boot  C:\Users\12042\k40-boot-backup-20261214\boot_a.img
fastboot reboot
```

`vbmeta` 一般不用动（本来就是 orange，签名校验没开）。

---

## 4. 刷完怎么验收（一步步，不靠感觉）

```bash
adb shell
su

# 4.1 内核真的换了
uname -v                      # 构建时间应该是今天
zcat /proc/config.gz | grep -E '^CONFIG_(PID_NS|IPC_NS|SYSVIPC|POSIX_MQUEUE|DEVTMPFS)=y'

# 4.2 命名空间真的能用（关键！之前是 Operation not permitted）
unshare --pid --fork true;  echo "pid_ns exit=$?"
unshare --ipc true;         echo "ipc_ns exit=$?"
ls /proc/self/ns/             # 应该出现 pid / ipc / user

# 4.3 系统还健康
lsmod                         # 看有没有模块加载失败
dmesg | grep -ci "disagrees about version"    # 必须为 0，不为 0 就是 kABI 撞了
getprop sys.boot_completed    # 1

# 4.4 装 Droidspaces APK，跑内置检测
#    设置 → Requirements → Check Requirements
#    要求 [MUST HAVE] 与 [RECOMMENDED] 全绿
```

四项都过，才算成功；任何一项不过是回滚 + 我这边重新调 config。

---

## 5. 容器选型（4.19 的限制，别踩）

| 发行版 | systemd | 4.19 适配 |
|---|---|---|
| Debian 13 | 257 | ✅ 首选 |
| Ubuntu 24.04 | 255 | ✅ 可以 |
| Ubuntu 26.04 | 259+ | ⚠️ 缺 new mount API，会走降级路径，不建议 |
| Arch | 最新 | ⚠️ rolling，systemd 版本随时超标 |
| Alpine | OpenRC | ✅ 稳 |

---

## 6. 风险清单（诚实版）

1. **kABI / CRC**：现役内核 `CONFIG_MODVERSIONS=y`，且 `SYSVIPC` 会往 `struct nsproxy` 等结构里加字段。理论上会让 46 个预编译 .ko 的 CRC 失配。**实测缓解点**：这些 .ko 现在一个都没加载（lsmod=0），且 dmesg 无失配记录。刷完务必查第 4.3 条。
2. **编译器差异**：原版用 ZyC clang 15.0.7，CI 默认用 Ubuntu 的 clang-15（同大版本）。若出现诡异 panic，第一步换 AOSP r487747c 的 clang 再试。
3. **Rom 是 HyperOS 底**：`fastboot boot`（临时启动不写盘）在这类机型上不一定成；所以手册走"先备份→dd/fastboot flash boot→不回滚不动别的分区"。
4. **不要动** `vbmeta` / `vendor_boot` / `super`，只碰 `boot_a`。
