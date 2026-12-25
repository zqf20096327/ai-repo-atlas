# Normahub/dictator-liberated

⭐ 20 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Normahub/dictator-liberated) · [官网](https://normahub.cc/dictator) · 组织维护

**Linux/Windows 开源 AI 桌面 Agent，VM 沙箱隔离执行**

以 Rust + Tauri v2 构建的 Telegram Dictator 清洁室开源实现，面向 Linux 与 Windows 用户。核心机制：AI Agent 运行在专用 Debian QEMU/KVM（或 WHPX）虚拟机中，通过 VSOCK 与宿主通信；API 密钥留在宿主密钥库并经 SSRF 防护代理注入；内置离线 Whisper 语音输入、宿主侧 MCP 客户端（最多 20 个服务器、5 个预设）与 Telegram 双向控制。提供 .deb/.rpm/Arch/Windows 预编译包，也可从源码构建（需 Rust 1.89+、Node.js 22+、pnpm 10+）。以 AS-IS 分发，代码由 AI 辅助编写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 在 QEMU/KVM/WHPX 虚拟机沙箱内执行，经 VSOCK 通信
- 离线 Whisper 语音转文字，音频不上传云端
- 宿主 MCP 客户端支持 Stdio 与 Streamable HTTP（OAuth 2.1）
- BYOM：Ollama/LM Studio 本地模型或任意 OpenAI 兼容 API

## 适用场景

- 在隔离虚拟机中让 AI Agent 执行桌面自动化任务
- 完全离线环境下运行语音听写与本地模型
- 通过 Telegram 远程控制电脑上的 Agent
- 接入自有 MCP 服务器扩展 Agent 工具

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source clean-room alternative to Telegram Dictator for Linux &amp; Windows, built with Rust and Tauri v2: isol
> L74:  Runs Hermes Agent inside a dedicated Debian QEMU/KVM (or WHPX) virtual machine over VSOCK (<code>8642</code>). Ena
> L80:  Strictly local Whisper speech-to-text with global push-to-talk HUD and zero cloud audio uploads. Includes a host-s

## 星数曲线

```mermaid
xychart-beta
    title "Normahub/dictator-liberated 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 21
    line [3, 10, 17, 18, 19, 20]
```

2026-12-16 3 → 2026-12-25 20（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `f4537ee1aa47` · [字段定义](../../DATASET.md)*
