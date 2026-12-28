# HosniBelfeki/actilo

⭐ 16 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/HosniBelfeki/actilo) · [官网](https://actilo.github.io) · 个人维护

**面向桌面用户的语音/屏幕 computer-use agent，单 Go 二进制**

Go 编写的桌面计算机操作 agent：读取屏幕截图、活动窗口与辅助功能树，由模型流式输出逐行命令，驱动点击、输入、滚动，并即时执行首行。提供 Drive/Background/Guide/Dry run 四种模式、代码级安全门（危险步骤批准、出站白名单、密钥脱敏、HUD 防护）、本机 CPU 语音（Phonon TTS）与可配置 STT。分发为 Windows/macOS/Linux 安装包及 Docker 沙箱，另有 MCP server 与 TypeScript/Python SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Go 二进制（5/10/4 MB），无 Python/Electron 运行时
- 四模式执行，Dry run 只规划不改动真实系统
- 代码级安全：风险步骤批准、egress 白名单、Esc 两下接管停止
- MCP server 与 TypeScript/Python SDK，支持本机 Ollama

## 适用场景

- 用语音或文字让 agent 代为操作桌面应用完成任务
- 用 Dry run 模式在不改动系统的前提下预演操作步骤
- 通过 Docker 虚拟桌面安全试用 computer-use agent

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L50: Actilo sees your screen, understands what you ask, and acts: it clicks, types and scrolls while you watch. The mode
> L55: - **Any model.** OpenAI, Anthropic, Google Gemini and Gemini Live, OpenRouter, Vercel AI Gateway, Ollama on your ow
> L57: - **Safety in code, not in the prompt.** Approval for risky steps, an egress allowlist, secret redaction, and a HUD

## 星数曲线

```mermaid
xychart-beta
    title "HosniBelfeki/actilo 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 4 --> 17
    line [5, 9, 10, 12, 14, 16, 16]
```

2026-12-21 5 → 2026-12-28 16（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d33ada0d8c27` · [字段定义](../../DATASET.md)*
