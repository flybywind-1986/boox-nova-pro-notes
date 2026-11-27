# BOOX Nova Pro 折腾记录（Android 6 · 免 root 精简）

> 记录时间：2026-11-27
> 设备：Onyx BOOX Nova Pro（7.8" 墨水屏，1872×1404，300 PPI）
> 结论先行：**没 root，也不需要 root**。用 adb 完成了预装冻结、桌面尝试和系统探测，全程可逆。

---

## 1. 设备与初始状态

| 项目 | 值 |
|---|---|
| 型号 | NovaPro |
| 平台 | 瑞芯微 RK3288（ARMv7，4 核） |
| Android | 6.0.1（API 23） |
| 固件 | `2023-06-08_20-15_3.3.2_cd8a1c2` |
| 内核 | 3.10.0 #292（2023-06-01 构建） |
| 屏幕 | 1404×1872，density 300 |
| 分区 | `mmcblk0p10` = /system（1.5G），`mmcblk0p14` = /data（26.5G） |
| 初始包数 | 67 个系统包 + 4 个第三方包 |
| root | 无（`/system/bin/su`、`/system/xbin/su` 均不存在） |

Windows 侧识别为 WPD 设备 `NovaPro`，USB `VID_2207`（Rockchip）、`PID_0015`，MTP 模式。

---

## 2. 前期调研：这台机器不能走常规路线

网上通用的「解 BL 锁 → fastboot 刷 Magisk 补丁 boot」流程，在这台 RK3288 的 Android 6 上**不成立**：

1. **没有 fastboot**。RK3288 的 Android 6 引导程序只提供 maskrom/loader 模式，刷写必须用 RKDevTool（Windows）+ 瑞芯微驱动。
2. **官方 recovery 的 sideload 有签名校验**。社区实测 `adb sideload` 任意自制包会返回 `footer is wrong` / `signature verification failed`。
3. **改固件包重打包也走不通**。`update.upx` 的加密是可解的（NovaPro 的 AES key/IV 在 [Hagb/decryptBooxUpdateUpx](https://github.com/Hagb/decryptBooxUpdateUpx) 的 `BooxKeys.csv` 里），但解出来改了 `system.img` 之后，没有对应的签名/加密回写通路，设备不会接受。
4. **GitHub 上没有 Nova Pro 专用方案**。检索到的都是 Qualcomm / Android 11+ 机型：

   | 项目 | 机型 | 方案 | 适用本机 |
   |---|---|---|---|
   | [xieincz/boox_root](https://github.com/xieincz/boox_root) | Nova/Note 一代 | 改装版 KingRoot → SuperSU | 唯一对口，未验证 |
   | [jdkruzr/BooxPalma2RootGuide](https://github.com/jdkruzr/BooxPalma2RootGuide) | Palma 2 | Magisk | 否 |
   | [dynamicfire/boox-p6pro-root](https://github.com/dynamicfire/boox-p6pro-root) | P6 Pro | Magisk | 否 |
   | [n0dal/inkroot](https://github.com/n0dal/inkroot) | Note Max | Magisk + EDL | 否 |
   | [Zeusx212/onyx-c69hd-root](https://github.com/Zeusx212/onyx-c69hd-root) | C69HD | Magisk | 否 |

5. **Android 9 升级包：历史上发放过，但现在拿不到。** 2021 年 4 月文石曾通过 Google 表单向 Note Pro / Nova Pro 用户小范围发放 Android 9 刷机包和教程（MobileRead 有多个实测成功案例），升级后引导程序才带 fastboot。该入口早已失效，官方下载页至今只提供 Android 6 的 3.3.2 固件——**按现状算「没有」，不能作为可行路线**。

---

## 3. 打通 ADB 的过程

**背景**：文石把原生 Android 设置藏起来了，桌面上的「设置」是文石自己的界面。它的「关于 → 其他信息」页只有 IP、蓝牙地址、内核版本、已开机时间——**没有原生 Build number**，点它不会有任何反应。

![文石的自定义「其他信息」页](images/settings-other-info.jpg)

![文石的「关于」页，版本号是 OTA 构建号](images/settings-about.jpg)

**做法**：装 [Activity Launcher](https://github.com/ActivityLauncher/ActivityLauncher)（开源，minSdk 16），用它直接打开被隐藏的 `com.android.settings`：

1. Activity Launcher → 搜索 `settings` → 打开 `com.android.settings`
2. 进入 **开发者选项**——本机固件里这一项直接可见，**不需要**连点版本号解锁
3. 打开 **USB 调试**
4. 插线，设备弹「允许 USB 调试」，勾选「一律允许」

之后 `adb devices` 正常：

```
0123456789ABCDEF       device product:NovaPro model:NovaPro device:NovaPro
```

---

## 4. 能力矩阵（Android 6 / 未 root，实测）

| 命令 | 结果 | 说明 |
|---|---|---|
| `pm disable-user --user 0 <pkg>` | ❌ 无效 | 返回 `new state: default`，包状态不变 |
| `pm disable <pkg>` | ❌ 无效 | 同上 |
| `pm hide <pkg>` | ✅ 有效 | `new hidden state: true`，可 `pm unhide` 还原 |
| `pm uninstall --user 0 <pkg>` | ✅ 有效 | 返回 `Success`，只对当前用户移除，系统分区不动 |
| `wm density <n>` / `wm density reset` | ✅ 有效 | 全局覆盖，重启保留，可重置 |
| `cmd package ...` | ❌ | Android 6 没有 `cmd` 二进制 |
| `pm resolve-activity` | ❌ | 该版本 `pm` 无此子命令 |
| `pm query-activities` | ❌ | 同上 |

结论：**冻结/精简预装不需要 root**。

> 注：经测试 `pm uninstall --user 0` 删除包后，可用 `pm install -r /system/app/<App>/<App>.apk` 装回（本次测试过 `PrintSpooler`，返回 `Success`）。

---

## 5. 实际做了什么

### 5.1 冻结 16 个预装包（`pm hide`，全部可逆）

| 分组 | 包名 |
|---|---|
| 文石自带 | `com.onyx.mail`、`com.onyx.music`、`com.onyx.dict`、`com.onyx.easytransfer`、`com.onyx.android.production.test` |
| Google | `com.android.vending`、`com.google.android.gms`、`com.google.android.gsf`、`com.google.android.gsf.login`、`com.google.android.syncadapters.calendar` |
| 遗留无用 | `com.android.phasebeam`、`com.android.noisefield`、`com.svox.pico`、`jp.co.omronsoft.openwnn`、`com.android.exchange`、`com.android.printspooler` |

`com.onyx.appmarket`（应用市场）曾一并冻结，后按要求恢复，当前未隐藏。

**没有动**（动了会出事）：`com.onyx`（桌面框架）、`com.onyx.kreader`（阅读）、`com.onyx.android.note`（笔记）、`com.android.systemui`、`com.onyx.kime`（输入法）。

效果：可见包从 71 个降到 54 个，桌面图标消失，后台不再拉起。

### 5.2 还原脚本

```powershell
$adb = "$env:LOCALAPPDATA\boox-root\platform-tools\adb.exe"
foreach ($p in @(
  "com.onyx.mail","com.onyx.music","com.onyx.dict","com.onyx.easytransfer",
  "com.onyx.appmarket","com.onyx.android.production.test",
  "com.android.vending","com.google.android.gms","com.google.android.gsf",
  "com.google.android.gsf.login","com.google.android.syncadapters.calendar",
  "com.android.phasebeam","com.android.noisefield","com.svox.pico",
  "jp.co.omronsoft.openwnn","com.android.exchange","com.android.printspooler"
)) { & $adb shell "pm unhide $p" }
```

### 5.3 没有做的事

- **没有 root**，系统分区、boot、recovery 均未改动
- **没有改 DPI**（保持 300）
- **没有换桌面**（见下一节）

---

## 6. 电子墨水屏桌面方案对比

目标是「换个桌面」，实测下来这块是 Android 6 最大的瓶颈，现在活跃的极简桌面基本都要求 Android 7+。

| 桌面 | 兼容 Android 6 | 现状 | 实测结论 |
|---|---|---|---|
| **文石原生** | ✅ | 在维护 | 墨水屏刷新、残影、字体专门调过，实际最难被替代，**最终保留** |
| [ReLaunchX](https://f-droid.org/packages/com.gacode.relaunchx) 2.1.5 | ✅ 能装能跑 | F-Droid 可下（583KB） | 专为 e-ink、在 Onyx Boox Max 上开发、自带文件管理器；但 `targetSdk 15`（2015 年水平），首次启动弹「Wrong model」，之后对话框触摸无响应，已卸载 |
| [Simple Ink Launcher](https://github.com/dsimbiriatin/simple-ink-launcher) 1.1 | ✅（Android 4.2+） | 2019 停更 | 设计最贴合墨水屏（默认阅读器、隐藏应用、WiFi/背光开关），但 Bitbucket 下载已失效（免费计划不支持下载），需自行编译 |
| [KISS](https://github.com/Neamar/KISS) 3.29 | ⚠️ 装了但体验不行 | 在维护 | 2026 年版本用了较新 API，老系统上不稳；界面本身是合适的纯列表形态 |
| [Olauncher](https://github.com/tanujnotes/Olauncher) | ❌ | 活跃 | `minSdk 24`（Android 7.0），装不上 |
| [Slim Launcher](https://github.com/sduduzog/slim-launcher) | 未知 | 2022 停更 | release 无 APK，需自行编译 |

![ReLaunchX 的「Wrong model」提示](images/relaunchx-wrong-model.png)

![最终回到文石原生桌面](images/native-launcher.png)

---

## 7. root 路线分析（为什么最终没做）

| 路线 | 可行性 | 风险 |
|---|---|---|
| KingRoot（改装版）→ SuperSU | 社区在 Nova/Note 一代有成功报告，**未在本机验证** | 第三方提权工具，可能失保；失败需重刷 |
| Magisk 补丁 boot.img | ❌ 无 fastboot，只能 RKDevTool maskrom 刷写 | 多例刷完卡在 "Rebooting to bootloader" |
| 改 `update.upx` 注入 su | ❌ recovery 签名校验 | 刷不进，可能变砖 |
| 升 Android 9 再 Magisk | ❌ 拿不到升级包（2021 年小范围发放过，入口已失效） | 整机刷写，变砖需 maskrom 救砖 |

**判断**：本机需求（冻结预装、DPI、桌面）adb 已全部覆盖，root 的边际收益只剩「物理删除 /system 里的 APK」和「装 Xposed 模块」，不值得承担变砖风险。

---

## 8. 命令速查

```bash
# 连接与信息
adb devices -l
adb shell getprop ro.build.version.release
adb shell wm size; adb shell wm density

# 冻结 / 解冻
adb shell pm hide <pkg>
adb shell pm unhide <pkg>

# 仅对当前用户卸载（可 pm install 装回）
adb shell pm uninstall --user 0 <pkg>
adb shell pm install -r /system/app/<App>/<App>.apk

# 改 DPI（重启保留）
adb shell wm density 320
adb shell wm density reset

# 截图（注意：PowerShell 的 > 重定向会损坏 PNG）
adb shell screencap -p /sdcard/s.png && adb pull /sdcard/s.png .\s.png
```

---

## 9. 踩坑清单

1. **文石的「版本号」不是 Build number**——在「其他信息」页点它不会有任何反应；要进原生设置得用 Activity Launcher 打开 `com.android.settings`，本机固件的「开发者选项」直接可见，无需解锁步骤。
2. **Android 6 的 `pm disable-user` 对 shell 是空操作**，返回成功但状态不变；要用 `pm hide`。
3. **PowerShell 5.1 的 `>` 重定向会破坏二进制**（`adb exec-out screencap -p > s.png` 得到的 PNG 解不开），必须 `screencap` 到设备再 `adb pull`。
4. **Activity Launcher 在 Android 6 上有后台崩溃**：它用了 SQLite 3.15+ 的行值语法 `(a,b) IN (SELECT ...)`，Android 6 的 SQLite 3.9 直接报语法错误。不影响启动设置页。
5. **KISS 3.29 在这台机器上不可用**，老版本（2019–2020 世代，minSdk 21）可能可以，但没继续试。
6. **raw.githubusercontent.com 在本机不稳定**，下载 APK 会截断（1,522,304 / 1,554,446 字节），必须校验长度和 SHA256。
7. **ReLaunchX 的对话框点不动**（targetSdk 15 的触摸事件处理问题），只能强杀退出。

---

## 10. 最终状态

| 项目 | 值 |
|---|---|
| 桌面 | 文石原生（`com.onyx/.reader.main.ui.MainActivity`） |
| 可见包 | 54 |
| 已冻结 | 16 |
| DPI | 300（未改） |
| root | 无 |
| 第三方应用 | 酷安、晋江、讯飞语音、Activity Launcher |

---

## 免责声明

以上操作均在自有设备上进行，目的是精简预装、改善使用体验。修改系统状态有风险，**还原方法已在第 5.2 节给出**。不同固件版本的 `pm` 行为可能不同，执行前请先备份。

## 参考

- [Activity Launcher](https://github.com/ActivityLauncher/ActivityLauncher)
- [decryptBooxUpdateUpx](https://github.com/Hagb/decryptBooxUpdateUpx)
- [ReLaunchX](https://f-droid.org/packages/com.gacode.relaunchx)
- [Simple Ink Launcher](https://github.com/dsimbiriatin/simple-ink-launcher)
- MobileRead：[Note Pro and Nova Pro Upgrade to Android 9](https://www.mobileread.com/forums/showthread.php?t=339114)

---

## 11. 另：阅读 App（Legado）书源配置

2026-11-27 在同一台设备上给「阅读」（Legado 3.22）配置了书源，最终导入 **362 条**，过程与踩坑见 👉 [legado-sources.md](legado-sources.md)

要点：
- 选源优先「经校验、有维护记录」的仓库（tickmao/Novel 363 条校验版 + XIU2/Yuedu 22 条），合并去重后 351 条
- 用 `adb reverse` + 本地 HTTP 服务 + `legado://import/bookSource?src=...` 实现全自动导入（`file://` 不被支持）
- 导入对话框的「确认」按钮纵坐标随条目数浮动（1 条约 1069、10 条约 1636、351 条约 1733），固定坐标点击会静默失败
- 验证以 Web 服务 `/getBookSources` 的返回为准，不要看 UI 计数
