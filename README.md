# Gnirehtet 一键全自动版

通过一根 USB 数据线，让 **Android 手机使用电脑的网络**（反向网络共享 / Reverse Tethering）。
全网无 root，插上手机、双击运行，剩下的自动完成。

> 本项目基于 [Genymobile/gnirehtet](https://github.com/Genymobile/gnirehtet) v2.5.1（Apache-2.0）改造，
> 在原版基础上增加了 **图形界面 + 一键全自动流程 + 掉线自愈重连**。

---

## 特性

| | |
| --- | --- |
| 🖱 **一键全自动** | 双击即启动；检测到手机自动安装 APK、清理映射、启动中继和客户端 |
| 🔄 **掉线自愈** | 后台每 6 秒检查一次；隧道断开会自动重建端口映射并重新拉起客户端 |
| 💬 **中文提示** | 设备状态（已连接 / 未授权 / 已断开）实时显示；常见报错自动给出解决办法 |
| 🪟 **无黑框 GUI** | 原生 Windows 窗口，Apple 风格界面，日志实时滚动 |
| 🧩 **自带 adb** | 已内置 `adb.exe`，无需再单独安装 Android SDK |
| 🍎 单实例 | 不会重复打开多个窗口；关闭窗口自动清理进程和端口映射 |

---

## 目录内容

| 文件 | 说明 |
| --- | --- |
| `gnirehtet-run.cmd` | **入口，双击它** |
| `gnirehtet-gui.exe` | 一键全自动图形界面（本项目新增） |
| `gnirehtet.exe` | 原版 Rust 中继与 CLI |
| `gnirehtet.apk` | 手机端客户端 |
| `adb.exe` / `AdbWinApi.dll` / `AdbWinUsbApi.dll` | Android 调试桥（Google platform-tools） |

---

## 使用方法

### 1. 手机端准备（只需做一次）

1. 打开「设置 → 关于手机 → 版本信息」，连续点击「软件版本号」7 次，开启开发者选项
2. 进入「开发者选项」，打开：
   - **USB 调试**
   - **USB 调试（安全设置）**（vivo / 小米等国产系统必需，否则无法拉起客户端）
   - **不锁定屏幕**（充电时屏幕保持唤醒，避免锁屏后掉授权）
   - 部分手机还需要打开「USB 安装」
3. 数据线连接电脑，手机弹出「允许 USB 调试吗？」→ 勾选「始终允许」→ 允许
4. 通知栏里把 USB 模式选成「管理文件」

### 2. 电脑端运行

1. 解压本一键包
2. 双击 **`gnirehtet-run.cmd`**
3. 程序会自动检测手机并开始共享；手机弹出「VPN 连接请求」时点 **允许**
4. 手机状态栏出现 🔑 钥匙图标，说明已经生效，流量开始走电脑网络

> 首次启动会自动把 `gnirehtet.apk` 安装到手机。
> 使用期间请保持数据线连接、本窗口不要关闭。

---

## 常见问题

**Q：状态一直显示「未检测到设备」？**
检查数据线是否支持数据传输、换个 USB 口（台式机插后面板）、手机是否解锁，以及「USB 调试」是否打开。

**Q：显示「设备未授权」？**
手机上会弹出「允许 USB 调试吗？」，点允许并勾选「始终允许」；如果没弹窗，开发者选项里先点一次「撤销 USB 调试授权」再重新插线。

**Q：日志出现 `WRITE_SECURE_SETTINGS` 报错？**
开发者选项里打开「**USB 调试（安全设置）**」（可能需要登录厂商账号），然后点界面上的「重新连接」。

**Q：显示已连接但没网 / 日志一直不动？**
按界面提示点「重新连接」，或者拔插一次数据线——看门狗也会自动修复。仍不行时把日志内容截图反馈。

**Q：手机锁屏后掉线？**
开发者选项里打开「不锁定屏幕」；使用期间让手机保持解锁亮屏状态。

**Q：需要 root 吗？**
不需要。手机和电脑都不需要 root。

**Q：支持 iPhone 吗？**
不支持，仅支持 Android 5.0（API 21）及以上。

---

## 原版命令行用法（参考）

以下为原版 gnirehtet 的功能说明，本一键版已自动完成其中大部分步骤。

```bash
# 启动（保持前台运行，Ctrl+C 结束）
gnirehtet run

# 对所有已连接/随后连接的设备自动反向共享
gnirehtet autorun

# 分步执行
gnirehtet relay            # 启动中继服务器
gnirehtet install [serial] # 安装 apk
gnirehtet start [serial]   # 启动客户端
gnirehtet stop [serial]    # 停止客户端
gnirehtet tunnel [serial]  # 重置隧道（拔插数据线后恢复连接）
```

环境变量：

| 变量 | 作用 |
| --- | --- |
| `ADB` | 指定 `adb` 可执行文件路径 |
| `GNIREHTET_APK` | 指定 `gnirehtet.apk` 路径 |

原版说明：仅转发 IPv4 的 TCP / UDP 流量，不支持 IPv6；支持 GNU/Linux、Windows、macOS（Java 版需 Java 8 运行时，Rust 版无需）。

---

## 致谢与许可

- 原作者：Romain Vimont / [Genymobile](https://github.com/Genymobile)，项目 [gnirehtet](https://github.com/Genymobile/gnirehtet)
- 名称来源：`rev <<< tethering`
- 本项目遵循 **Apache License 2.0**，详见 [LICENSE](LICENSE)（原版版权声明：Copyright (C) 2017 Genymobile）

```text
Copyright (C) 2017 Genymobile

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
