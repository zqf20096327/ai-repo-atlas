# Normahub/dictator-liberated

⭐ 21 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Normahub/dictator-liberated) · [官网](https://normahub.cc/dictator) · 组织维护 · 中文 README

**Linux/Windows 桌面 AI agent：VM 沙箱执行、本地语音输入、BYOM**

以 Rust/Tauri v2 构建的桌面 AI agent 应用，作为 Telegram Dictator（macOS 专有）的 clean-room 开源实现，覆盖 Linux 与 Windows。核心机制：agent 运行在独立的 Debian QEMU/KVM（或 WHPX）虚拟机内，通过 VSOCK 与宿主通信；凭据只存宿主钥匙串并经 SSRF 防护代理注入，不在 VM 落盘；交互确认卡强制 Enter 永不批准。提供 100% 离线 Whisper 语音输入、宿主侧 MCP 客户端（Stdio/Streamable HTTP/OAuth 2.1，5 个预设）与双向 Telegram 控制。模型自选：Ollama/LM Studio 本地端点、自有 API key 或 Norma 网关。提供 exe/deb/rpm 安装包，源码构建需 Rust 1.89+/Node 22+/pnpm 10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- QEMU/KVM（Windows 为 WHPX）隔离 VM 中执行 agent 命令，聊天内可实时 VNC 观看/接管
- 零密钥 guest：API key/OAuth/Telegram 凭据仅存宿主，经 SSRF 防护代理注入并做流式密钥脱敏
- 本地 Whisper 离线语音输入（push-to-talk HUD），音频不上云
- 宿主侧 MCP 客户端支持最多 20 个外部服务器，内置 5 个预设

## 适用场景

- 在隔离虚拟机中让 AI agent 执行桌面自动化任务
- 完全离线环境下使用语音输入与本地模型驱动 agent
- 通过 Telegram 远程控制家中机器上的 agent
- 接入自己的 MCP 服务器扩展 agent 工具

## 场景标签

`AI 助手` `GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source clean-room alternative to Telegram Dictator for Linux &amp; Windows, built with Rust and Tauri v2: isol
> L88:  Runs Hermes Agent inside a dedicated Debian QEMU/KVM (or WHPX) virtual machine over VSOCK (<code>8642</code>). Ena
> L94:  Strictly local Whisper speech-to-text with global push-to-talk HUD and zero cloud audio uploads. Includes a host-s

## 星数曲线

```mermaid
xychart-beta
    title "Normahub/dictator-liberated 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 22
    line [3, 10, 17, 18, 19, 20, 21, 21]
```

2026-12-16 3 → 2027-01-02 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `14e31aca4df4` · [字段定义](../../DATASET.md)*
