# ChipVerse Plugin Registry

这里分发 ChipVerse 的签名硬件插件。当前预发行渠道为 **Atlas 1.2.0 Beta**，仅适用于 ChipVerse Staging 测试。

## 安装

1. 打开 Windows 测试版，在「插件市场」中将发行渠道切换为 **Beta**。
2. 搜索 `cv-labs.h747xi-board`，核对依赖后安装。按需选择显示插件。
3. 在「授权中心」使用有效的 Staging 授权解锁加密芯片插件。公开下载不授予芯片运行权限。

[Beta 附件](https://github.com/wuyijing-dev/ChipVerse-Registry/releases/tag/atlas-beta-1) · [签名索引](https://github.com/wuyijing-dev/ChipVerse-Registry/releases/download/atlas-beta-1/index.json)

客户端使用内置公钥验证索引及插件签名，并核对包摘要。当前索引到期时间为 2026-12-19 07:24:57 UTC。若验证失败，请检查系统时间和网络，并等待维护者更新索引。请勿公开激活码、授权文件或设备信息。

## 使用范围

- `cv-labs.h747xi-display` 和 `cv-labs.h747xi-board` 仅限 ChipVerse Beta 测试使用，保留所有权利。
- 本次发布的六个 `example.*` 显示插件保留各自的 [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/) 声明。

This repository distributes signed plugin artifacts only. The two Atlas packages are for ChipVerse Beta testing only. All rights reserved. The six example display plugins retain their CC0-1.0 declarations. Downloading an encrypted plugin does not grant a license to run it.