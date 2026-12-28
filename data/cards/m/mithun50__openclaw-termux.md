# mithun50/openclaw-termux

⭐ 1,774 · Dart · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mithun50/openclaw-termux) · [官网](https://github.com/mithun50/openclawd-termux#readme) · 个人维护

**在 Android 上一键运行 OpenClaw AI 网关的 Flutter 应用**

通过 proot 搭建 Ubuntu 环境、安装 Node.js 22 与 OpenClaw 网关，并提供原生 Flutter UI 管理：一键安装（下载约 500MB rootfs + Node.js）、内置终端模拟器、网关启停与健康检查、日志查看、WebView 仪表盘、SSH 远程访问，以及可选安装 Go/Homebrew/OpenSSH。另提供 Termux CLI 包（openclawx）。应用可作为 node 通过 WebSocket 向 AI 暴露 9 类 Android 设备能力（相机、定位、传感器等 21 条命令）。要求 Android 10+、约 500MB 存储空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装 Ubuntu rootfs + Node.js 22 + OpenClaw，无需 root
- 9 类设备能力/21 条命令通过 WebSocket node 协议暴露给 AI
- 11 个 AI 提供商的 API key 配置与模型选择
- 双形态：Flutter 独立应用与 Termux CLI 包

## 适用场景

- 在 Android 手机上运行 OpenClaw AI 网关而无需电脑
- 让 AI 助手调用手机相机、定位、传感器等设备能力
- 通过 SSH 从同网段电脑访问手机上的 Ubuntu proot 环境

## 场景标签

 · 领域:AI 基础设施/移动端运行时

## 证据(README 行号)

> L14: > Run **OpenClaw AI Gateway** on Android - standalone Flutter app with built-in terminal, web dashboard, optional d
> L48: OpenClaw brings the OpenClaw AI gateway to Android. It sets up a full Ubuntu environment via proot, installs Node.j
> L66: - **AI Providers** - Configure API keys and select models for 11 providers (Anthropic, OpenAI, Google Gemini, OpenR

## 星数曲线

```mermaid
xychart-beta
    title "mithun50/openclaw-termux 星数(近 20 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1760 --> 1775
    line [1761, 1763, 1764, 1765, 1766, 1767, 1768, 1767, 1770, 1769, 1767, 1768, 1767, 1766, 1768, 1767, 1768, 1772, 1774, 1774]
```

2026-11-29 1,761 → 2026-12-28 1,774（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `74d88fd296d5` · [字段定义](../../DATASET.md)*
