# Catta macOS 1.1.7

发布日期：2026-12-02

## 本次修复

- 修复桌宠向上拖动到屏幕上方后，窗口被 macOS 限制在原位置、猫咪无法继续跟随的问题。
- 桌宠窗口现在不再受 AppKit 默认屏幕边界夹制；用户拖动时，窗口可按鼠标位移继续移动。
- 移除了排查问题时临时加入的坐标诊断浮层，保留拖动修复。

## 使用与权限

应用支持 macOS 13 或更新版本，提供 Apple silicon 安装包。当前应用使用本地 ad-hoc 签名，未使用 Developer ID 签名或 Apple 公证；重新安装后 macOS 可能要求重新授权输入监控。输入监控仅用于可选键盘动画；密码框等安全输入场景由 macOS 屏蔽全局按键监听。

## 来源

本项目是基于 [heavenambulance123/Catta](https://github.com/heavenambulance123/Catta) 制作的独立 macOS 适配版本，保留上游项目来源并遵循其 MIT 许可；并非原作者官方发布。
