# Gnirehtet (v2.5.1)

本项目通过 `adb` 为 Android 设备提供**反向网络共享**（reverse tethering）：让设备使用它所连接电脑的互联网连接。它不需要任何 _root_ 权限（设备端和电脑端都不需要）。支持 _GNU/Linux_、_Windows_ 和 _Mac OS_。

目前它转发基于 [IPv4] 的 [TCP] 和 [UDP] 流量，但还不支持 [IPv6]（也许以后会支持？）。

[TCP]: https://en.wikipedia.org/wiki/Transmission_Control_Protocol
[UDP]: https://fr.wikipedia.org/wiki/User_Datagram_Protocol
[IPv4]: https://en.wikipedia.org/wiki/IPv4
[IPv6]: https://en.wikipedia.org/wiki/IPv6

_**本项目已不再积极维护，只修复重大阻断问题（例如构建失败）。不过它应该仍然可以使用。**_

## 版本分支

_Gnirehtet_ 提供两种实现：

 - **Java** 版；
 - **Rust** 版。

### 该选哪个？

请使用 **Rust** 实现。原生二进制程序占用更少的 CPU 和内存，并且不需要 _Java_ 运行环境。

_Gnirehtet_ 的中继服务器最初只用 Java 实现。好处是：只要安装了 _Java 8_ 运行时，同一个“二进制”就能在所有平台上运行。目前它仍在维护，以便在 Rust 版本出现问题时提供一个可用的替代方案。

## 环境要求

Android 应用要求至少 API 21（Android 5.0）。

仅 _Java_ 版本需要在电脑上安装 _Java 8_（JRE）。在基于 Debian 的发行版上，安装包 `openjdk-8-jre`。

### adb

你需要一个较新版本的 [adb]（需要实现 `adb reverse`，1.0.36 版本即可）。

它包含在 [Android SDK platform tools][platform-tools] 中。

在基于 Debian 的发行版上，也可以安装包 `android-tools-adb`。

在 Windows 上，如果你只是为本程序使用 `adb`，只需下载 [platform-tools][platform-tools-windows]，然后把以下文件解压到 _gnirehtet_ 目录：

 - `adb.exe`
 - `AdbWinApi.dll`
 - `AdbWinUsbApi.dll`

请确保你已在设备上[开启 adb 调试][enable-adb]。

[adb]: https://developer.android.com/studio/command-line/adb.html
[enable-adb]: https://developer.android.com/studio/command-line/adb.html#Enabling
[platform-tools]: https://developer.android.com/studio/releases/platform-tools.html
[platform-tools-windows]: https://dl.google.com/android/repository/platform-tools-latest-windows.zip

## 获取应用

### Homebrew

如果你使用 [Homebrew](https://brew.sh/)，安装会非常快。安装 Rust 版本：

```
brew install gnirehtet
```

### 下载

下载你想要版本的[最新发行版][latest]。

[latest]: https://github.com/Genymobile/gnirehtet/releases/latest

#### Rust

 - **Linux：** [`gnirehtet-rust-linux64-v2.5.1.zip`][direct-rust-linux64]  
   （SHA-256：_dee55499ca4fef00ce2559c767d2d8130163736d43fdbce753e923e75309c275_）
 - **Windows：** [`gnirehtet-rust-win64-v2.5.1.zip`][direct-rust-win64]  
   （SHA-256：_7f5b1063e7895182aa60def1437e50363c3758144088dcd079037bb7c3c46a1c_）
 - **MacOS：** [`gnirehtet-rust-macos64-v2.2.1.zip`][direct-rust-macos64]
   _（旧版本）_  
   （SHA-256：_902103e6497f995e1e9b92421be212559950cca4a8b557e1f0403769aee06fc8_）

[direct-rust-linux64]: https://github.com/Genymobile/gnirehtet/releases/download/v2.5.1/gnirehtet-rust-linux64-v2.5.1.zip
[direct-rust-win64]: https://github.com/Genymobile/gnirehtet/releases/download/v2.5.1/gnirehtet-rust-win64-v2.5.1.zip
[direct-rust-macos64]: https://github.com/Genymobile/gnirehtet/releases/download/v2.2.1/gnirehtet-rust-macos64-v2.2.1.zip

然后解压即可。

Linux 和 MacOS 压缩包包含：

 - `gnirehtet.apk`
 - `gnirehtet`

Windows 压缩包包含：

 - `gnirehtet.apk`
 - `gnirehtet.exe`
 - `gnirehtet-run.cmd`

#### Java

 - **所有平台：** [`gnirehtet-java-v2.5.1.zip`][direct-java]  
   （SHA-256：_816748078fa6a304600a294a13338a06ac778bcc0e57b62d88328c7968ad2d3a_）

[direct-java]: https://github.com/Genymobile/gnirehtet/releases/download/v2.5.1/gnirehtet-java-v2.5.1.zip

然后解压即可。压缩包包含：

 - `gnirehtet.apk`
 - `gnirehtet.jar`
 - `gnirehtet`
 - `gnirehtet.cmd`
 - `gnirehtet-run.cmd`

## 运行（简单方式）

_注意：在 Windows 上，请把下面命令中的 `./gnirehtet` 换成 `gnirehtet`。_

本应用没有界面，只通过电脑端控制。

如果你只想对一台设备启用反向网络共享，只需执行：

    ./gnirehtet run

反向网络共享会一直保持，直到你按下 _Ctrl+C_。

在 Windows 上，为方便使用，也可以直接双击 `gnirehtet-run.cmd`（它只是执行 `gnirehtet run`，不需要打开终端）。

第一次启动时会弹出权限请求窗口：

![request](assets/request.jpg)

只要 _Gnirehtet_ 处于活动状态，状态栏就会出现一个“钥匙”图标：

![key](assets/key.png)

另外，也可以为所有已连接（以及之后连接）的设备启用反向网络共享：

    ./gnirehtet autorun

## 运行（分步方式）

你可以分别执行各项操作（如果想同时对多台设备做反向共享，这会很有用）。

启动中继服务器并保持运行：

    ./gnirehtet relay

在 Android 设备上安装 `apk`：

    ./gnirehtet install [serial]

在另一个终端里，对每个客户端执行：

    ./gnirehtet start [serial]

停止某个客户端：

    ./gnirehtet stop [serial]

重置隧道（当 gnirehtet 运行期间设备被拔出再插回时，可用于恢复连接）：

    ./gnirehtet tunnel [serial]

只有当 `adb devices` 输出不止一台设备时，才需要 _serial_ 参数。

如需高级选项，不带参数运行 `./gnirehtet` 即可查看详情。

## 手动运行

`gnirehtet` 程序提供了一个简单的命令行接口，用于执行底层命令。你也可以手动调用这些命令。

启动中继服务器：

    ./gnirehtet relay

安装 apk：

    adb install -r gnirehtet.apk

启动客户端：

    adb reverse localabstract:gnirehtet tcp:31416
    adb shell am start -a com.genymobile.gnirehtet.START \
        -n com.genymobile.gnirehtet/.GnirehtetActivity

停止客户端：

    adb shell am start -a com.genymobile.gnirehtet.STOP \
        -n com.genymobile.gnirehtet/.GnirehtetActivity

## 环境变量

`ADB` 用于指定 `adb` 可执行文件的自定义路径：

```bash
ADB=/path/to/my/adb ./gnirehtet run
```

`GNIREHTET_APK` 用于指定 `gnirehtet.apk` 的自定义路径：

```bash
GNIREHTET_APK=/usr/share/gnirehtet/gnirehtet.apk ./gnirehtet run
```

## 为什么叫 _gnirehtet_？

    rev <<< tethering

（在 _Bash_ 中）

## 开发者

请阅读[开发者文档][developers page]。

[developers page]: DEVELOP.md

## 许可证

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

## 相关文章

- [Introducing “gnirehtet”, a reverse tethering tool for Android][medium-1]（[法语版][blog-1]）
- [Gnirehtet 2: our reverse tethering tool for Android now available in Rust][medium-2]
- [Gnirehtet rewritten in Rust][blog-2-en]（[法语版][blog-2-fr]）

[medium-1]: https://medium.com/@rom1v/gnirehtet-reverse-tethering-android-2afacdbdaec7
[blog-1]: https://blog.rom1v.com/2017/03/gnirehtet/
[medium-2]: https://medium.com/genymobile/gnirehtet-2-our-reverse-tethering-tool-for-android-now-available-in-rust-999960483d5a
[blog-2-en]: https://blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/
[blog-2-fr]: https://blog.rom1v.com/2017/09/gnirehtet-reecrit-en-rust/
