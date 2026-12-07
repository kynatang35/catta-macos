# Catta macOS

将 [Catta](https://github.com/heavenambulance123/Catta) 改造为可在 Apple silicon Mac 上运行的桌面宠物应用。

> 这是基于上游开源项目制作的独立 macOS 适配版本，并非原作者官方发布。Catta 原项目及其渲染器、角色素材版权归原作者 heavenambulance123 所有；上游 MIT 许可见 [源码包](Catta-macOS-source-v1.1.10.zip)中的 `CattaMac/Resources/UPSTREAM-LICENSE`。

## 为什么做这个版本

上游发布包提供的是 Windows 桌面应用，没有可直接运行的原生 macOS 程序。为了让 Mac 用户也能使用这只桌面打字猫，本项目保留 Catta 原有的 3D 渲染器与角色素材，另以 macOS 原生技术搭建窗口、菜单栏和系统权限适配层。

## macOS 版改进

- 日常生活配饰全年可用，支持 10 款各 5 色、四套推荐搭配和本机保存。
- 每年 12 月可在“猫猫配饰”中自由组合五件圣诞装扮。跨年自动摘下并隐藏，次年 12 月恢复选择。
- 使用 AppKit 与 WKWebView 封装为 Apple silicon 原生应用，渲染器和素材随应用本地打包。
- 桌宠窗口背景透明，可置顶、拖动；提供菜单栏显示/隐藏、设置与退出入口。
- 设置页适配屏幕尺寸，支持调整窗口大小和上下滚动；外观大小滑块实时缩放桌宠。
- 提供“输入监控”权限入口以启用可选的键盘动画。只传递物理按键编号，不读取输入文字或记录按键历史。
- 键盘监听会自动检查并恢复；诊断提示可以区分权限未授予、监听器未启动和按键事件已到达。
- 遵循 macOS 安全输入机制：密码框等安全输入场景下，系统会屏蔽全局按键监听。
- 设置保存在本机，并提供可选的登录时启动设置。

## 下载

最新版本 **1.1.10**（2026-12-07）：

- [Apple silicon 安装包](Catta-macOS-arm64-v1.1.10.zip)
- [1.1.10 源码包](Catta-macOS-source-v1.1.10.zip)
- [1.1.10 更新说明](RELEASE_NOTES-v1.1.10.md)

旧版安装包仍保留：[1.1.8](Catta-macOS-arm64-v1.1.8.zip) · [1.1.7](Catta-macOS-arm64-v1.1.7.zip) · [1.1.2](Catta-macOS-arm64-v1.1.2.zip) · [1.1.1](Catta-macOS-arm64-v1.1.1.zip) · [初始版](Catta-macOS-arm64.zip)。

应用最低支持 macOS 13。当前包为本地 ad-hoc 签名，未使用 Developer ID 签名或 Apple 公证；首次打开时 macOS 可能显示安全提示。

由于 ad-hoc 签名会随每次重新构建而变化，更新应用后 macOS 可能要求在“输入监控”中再次允许 Catta。若键盘动画在更新后停止，请从菜单栏打开“键盘监听权限…”，重新检查授权并重启应用。

## 从源码构建

需要 Apple silicon Mac、macOS 13 或更新版本，以及 Xcode Command Line Tools（提供 Swift 编译器）。将源码包解压到项目的 `macOS` 文件夹，确认目录为 `macOS/CattaMac`，然后在项目根目录运行以下命令。

```sh
sh macOS/CattaMac/build.sh
```

应用包会生成在 `outputs/Catta.app`。

## 启用键盘动画

点击菜单栏 Catta 图标 → **键盘监听权限…**，再到“系统设置 → 隐私与安全性 → 输入监控”中启用 Catta。此权限由用户自行决定是否授予。键盘动画只使用按键编号，不读取输入文字；macOS 的安全输入机制会屏蔽密码输入等安全场景下的全局按键监听，因此输入密码时不会被监听。

## 最近更新

详见 [1.1.10 更新说明](RELEASE_NOTES-v1.1.10.md)。
