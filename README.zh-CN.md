<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<p align="center">
  <img src="assets/idroid-logo.svg" alt="iDroid" width="96" height="96">
</p>

<h1 align="center">iDroid</h1>

<p align="center">
  在一个普通的 Android App 里，原生运行未经修改的 iOS。<br>
  不刷机，不 root，不模拟 CPU。
</p>

<p align="center">
  <a href="README.md">English</a> · 简体中文
</p>

<p align="center">
  <a href="https://idroid.run/">官网</a> ·
  <a href="https://github.com/tiann/iDroid/releases/latest">下载 APK</a> ·
  <a href="https://youtube.com/shorts/Af5EwiU-crM">演示视频</a> ·
  <a href="KNOWN-ISSUES.md">已知问题</a> ·
  <a href="https://github.com/tiann/iDroid/discussions">讨论区</a>
</p>

---

iDroid 让未经修改的 iOS 系统直接跑在 Android 手机的 arm64 处理器上，能进入主屏幕，也能打开 App。它只是一个普通应用，不需要 root 或刷机，也不用 CPU 模拟和虚拟机：一个叫 `ikernel` 的小程序代替了 Apple 的 XNU 内核。

> **项目仍在开发中**，会有粗糙的地方和缺失的功能。iDroid 不包含任何 Apple 软件：固件由 App 从 Apple 的服务器直接下载到你的设备上。

本文译自英文版 [README.md](README.md)，两者不一致时以英文版为准。文中链接的其他文档大多为英文。

## 演示

<p align="center">
  <a href="https://youtube.com/shorts/Af5EwiU-crM">
    <img src="https://img.youtube.com/vi/Af5EwiU-crM/maxresdefault.jpg" alt="iOS 27.2 在 Android 的一个普通应用里运行" width="600">
  </a>
</p>

<p align="center">
  <a href="https://youtube.com/shorts/Af5EwiU-crM">在 YouTube Shorts 上观看：iOS 27.2 在 Android 的一个普通应用里运行</a>
  · 在 <a href="https://idroid.run/">idroid.run</a> 体验交互演示
</p>

## 能做什么

- **普通应用，不刷机、不 root。** Android 系统和数据原封不动。切到别的应用时，iOS 在后台继续运行；强行停止或卸载 App，iOS 就会干净地关闭。
- **原生速度。** iOS 代码直接在手机处理器上执行，没有指令翻译。完成首次设置后，不到一分钟就能启动到主屏幕。
- **GPU 硬件渲染，最高 120 FPS。** 在受支持的 GPU 上，Metal 经由 Vulkan 跑在手机的 GPU 上，帧率最高可达屏幕刷新率；不支持时，iOS 改用 CPU 渲染。
- **全屏触控、手势、按键和声音。** 画面铺满全屏并避开摄像头开孔，支持 iOS 的边缘滑动（回到主屏幕、控制中心）和 Android 的音量键，iOS 的声音从手机扬声器播放。
- **可以上网。** iOS 应用共用 Android 设备的对外网络连接，iOS 内部的监听服务只限于本机回环地址。
- **安装 `.ipa` 应用。** 把 `.ipa` 文件分享给 iDroid，或者用“安装到 iOS”打开它，就能把未加密的应用装到主屏幕。（从 App Store 下载的应用是加密的，无法运行。）IPA 格式的 `.tipa` 文件也可以这样安装。如果文件是在 iOS 里下载的，先在 iDroid 的 Android 设置中安装 **iDroid 助手**，再从“文件”把它分享给 iDroid，并在 iOS 中确认。这不会提供 TrollStore 的权限。

## 工作原理

Android 手机和 iPhone 都是 arm64 架构，所以 iDroid 只需要换掉内核：

- **`ikernel` 扮演 XNU。** iOS 发出的每一个系统调用都由 `seccomp` 截获，交给 `ikernel` 应答，包括 BSD 调用、Mach IPC、IOKit 等。
- **真正的进程。** 每个 iOS 进程都是 App 沙盒里的一个 Linux 进程，它们通过共享内存共用内核状态。
- **Metal 跑在你的 GPU 上。** 在受支持的 GPU 上，Metal 通过 [reims-vgpu](https://github.com/steelbrain/reims-vgpu) 和 `metal2vulkan` 转成 Vulkan；不支持时用 CPU 渲染。
- **硬件是“描述”出来的，不是模拟出来的。** 屏幕、触控、音量键、扬声器和运动传感器都直接作为 iOS 自己的设备提供给它。运动传感器包括加速度计、陀螺仪和磁力计，也提供设备运动数据和手机朝向，所以画面会随手机旋转。

技术细节见 [docs/architecture.md](docs/architecture.md) 和 [gpu/README.md](gpu/README.md)。

## 设备要求

App 内的设置引导会自动检查你的设备。目前的设备和 GPU 兼容情况见 [KNOWN-ISSUES.md](KNOWN-ISSUES.md)。

| 项目 | 要求 |
| --- | --- |
| **处理器** | arm64，支持 LSE 原子指令 |
| **内核** | 处理器没有指针认证（PAuth）时，需要 Linux 4.19 或更新；有指针认证时，需要 Linux 5.13 或更新，或者已回移 PAC 密钥控制的内核（如 Android 5.10 GKI） |
| **内存** | iOS 需要 6 GB，推荐 8 GB。4 GB 仅提供实验性支持。设备支持内存扩展时建议开启 |
| **可用存储** | 50 GB（使用本地 IPSW 文件时可以少一些） |
| **GPU** | 可选。Vulkan 硬件渲染需要 Android 11 或更新版本以及受支持的 GPU，否则 iOS 用 CPU 绘制 |
| **固件** | iPhone 14 的 iOS 27.2.1，设置时从 Apple 的服务器下载（这是 Apple 的软件，适用 Apple 的许可协议，是否遵守该协议由你自己负责） |

## 快速上手

1. 从 [Releases](https://github.com/tiann/iDroid/releases/latest) 下载最新的 `iDroid-*.apk`，安装并打开。[beta](https://github.com/tiann/iDroid/releases/tag/beta) 预发布版在每次代码更新时构建，未经测试；打开 **设置 → 接收测试版** 后，App 也会提示这些版本。
2. 按首次运行的设置引导操作：
   - **检查设备：** 检查处理器、内核、内存、存储空间和 GPU。
   - **放开进程限制：** 解除 Android 对子进程（“幽灵进程”）数量的限制，并允许 App 在后台运行。Android 13 及以上在开发者选项里设置，Android 12 用 ADB。
   - **获取固件：** 从 Apple 的服务器下载所需固件（约 11 GB，可断点续传），也可以选择手机上已有的 IPSW 文件。
   - **准备固件：** 在手机上解包并准备固件，大约两分钟。
3. **启动 iOS。** 第一次启动会在 Apple 标志处停留几分钟，就像刚恢复完的 iPhone。之后每次启动不到一分钟，直接进入主屏幕（没有锁定屏幕，侧边按钮也不会锁屏）。

### 用 Docker 运行

iDroid 也可以在 `arm64` Linux 主机（Linux 5.13 或更新）或 Apple 芯片的 Mac 上运行（通过 OrbStack、Docker Desktop 或 Colima）。需要给 Docker 至少 8 GB 内存（在 macOS 上是分配给 Docker 虚拟机的内存），以及约 40 GB 可用磁盘空间：

```sh
docker run --rm -it \
  --platform linux/arm64 \
  --security-opt seccomp=unconfined \
  -p 127.0.0.1:8080:8080 \
  -v idroid-data:/data \
  ghcr.io/tiann/idroid:latest
```

镜像不包含 Apple 固件：第一次启动时，它会从 Apple 的服务器把所需的 iOS 固件（约 11 GB）下载到 `idroid-data` 卷并准备好根文件系统，以后运行会复用这个卷。启动完成后，打开 http://127.0.0.1:8080 即可使用网页交互界面。要在本地构建镜像或挂载可选的 iOS 端组件，见 [Dockerfile](Dockerfile) 和 [docker-compose.yml](docker-compose.yml)。

### 排查问题与反馈

提交 issue 之前，请先阅读 [KNOWN-ISSUES.md](KNOWN-ISSUES.md)。反馈问题需要附上日志：出现问题后，先不要重新打开 App（每次启动都会覆盖日志），长按 iDroid 图标 → **设置** → **分享日志**，再把 ZIP 文件附到 [问题反馈](https://github.com/tiann/iDroid/issues/new/choose) 中。

## 文档

想从源码构建 iDroid、了解它的内部原理或参与贡献，可以看这些文档：

| 文档 | 内容 |
| --- | --- |
| [docs/building.md](docs/building.md) | 从源码构建、从电脑部署、在电脑上准备固件 |
| [docs/development.md](docs/development.md) | 运行测试、`ikernel` 选项、远程画面与音频工具、调试 |
| [docs/architecture.md](docs/architecture.md) | 系统内部原理、Android App 细节、与宿主的连接、仓库结构 |
| [gpu/README.md](gpu/README.md) | 硬件渲染、GPU 部分的构建与测试、帧率基准测试 |
| [docs/gpu/README.md](docs/gpu/README.md) | GPU 工程笔记与驱动问题的规避方法 |
| [KNOWN-ISSUES.md](KNOWN-ISSUES.md) | 已知问题、设备要求、GPU 支持情况 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 许可证规则、DCO 签名、净室开发规定 |

## 法律声明

iDroid 是独立项目，与 Apple 和 Google 没有关联，也未获得它们的认可。iOS 和 iPhone 是 Apple Inc. 的商标；Android 是 Google LLC 的商标。

本仓库不包含固件，也不包含 Apple 的代码。`kernel/gen/` 中是系统调用和 MIG 例程的名称，取自 Apple 开源的 XNU 中的表；`gpu/bundle/compat/` 按这些源码给出的形式声明了少量调用和记录，并为链接引用了固件 IOGPU 框架中一个类的名称。

App 图标和开机画面中的 Android 机器人，复制或修改自 Google 创作并分享的作品，依据 [知识共享署名 3.0 许可协议](https://creativecommons.org/licenses/by/3.0/)中的条款使用。苹果图案由本项目自行绘制。

## 许可证

Copyright (C) 2026 the iDroid authors（即 git 历史中每个提交的作者）。

iDroid 是自由软件：你可以依据自由软件基金会发布的 GNU 通用公共许可证（第 3 版，或由你选择的任何更新版本）再分发和修改它（[LICENSE](LICENSE)）。发布 iDroid 是希望它有用，但**不提供任何担保**，也不包含对适销性或特定用途适用性的默示担保。每个源文件的第一行都注明了它的许可证（`SPDX-License-Identifier`）。以上只是说明，具体条款以 [LICENSE](LICENSE) 的英文原文为准。

依据 GPL 第 7(e) 条，该许可证不授予对“iDroid”名称和项目图案的任何商标权利：修改后的版本要使用自己的名称和图标（[TRADEMARKS.md](TRADEMARKS.md)）。

仓库和 App 中他人的作品仍适用其各自的许可证：

- `gpu/patches/` 是对 `reims-vgpu` 和 `metal2vulkan` 的修改。这两个项目属于各自的作者，采用 GNU GPL（第 2 版或更新）或 LGPL（第 3 版或更新）；这些补丁以及构建 bundle 时用到的 `gpu/bundle/compat/` 采用同样的许可证（`GPL-2.0-or-later OR LGPL-3.0-or-later`）。App 中附带的这两个组件，由 `gpu/sources.lock` 锁定的提交加上这些补丁构建而成。
- `tools/fwprep/aea/` 是 blacktop 的作品，采用 MIT 许可证（[其 LICENSE](tools/fwprep/aea/LICENSE)）。

提交的贡献采用所修改文件的许可证，并按开发者原创声明（DCO）签名，见 [CONTRIBUTING.md](CONTRIBUTING.md)。
