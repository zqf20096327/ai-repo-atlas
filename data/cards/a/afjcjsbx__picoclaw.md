# afjcjsbx/picoclaw

⭐ 68 · Go · MIT · 推送 2026-11-29 · [GitHub](https://github.com/afjcjsbx/picoclaw) · [官网](https://afjcjsbx.github.io/picoclaw/) · 组织维护 · 中文 README

**面向嵌入式/SBC 的超轻量自托管个人 AI 助手**

用 Go 编写的自托管个人 AI 助手，编译为单个静态二进制，宣称在 10–20 MB 内存、$10 级硬件上运行，秒级启动；支持 RISC-V/ARM/MIPS/x86-64/LoongArch。通过 model_list 配置接入 30+ LLM 提供商（含 Ollama/vLLM 本地部署），提供 19+ 聊天通道、MCP 服务器接入、插件系统、A2A 协议、基于规则的模型路由与 SQLite 会话记忆（Seahorse），带 Web UI 启动器。本仓库为 sipeed/picoclaw 的社区维护分支。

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

- 单静态二进制，覆盖 RISC-V/ARM/MIPS/x86-64/LoongArch
- 19+ 聊天通道（Telegram/Discord/Slack/WhatsApp/Matrix/微信等）
- MCP 原生接入与 Agent 插件 1.0.0 打包机制
- Seahorse 本地 SQLite+FTS5 会话记忆，可用 no_seahorse 构建标签裁剪

## 适用场景

- 在树莓派或 RISC-V 开发板上自托管个人 AI 助手
- 通过 Telegram/微信等聊天软件与本地配置的 LLM 对话
- 用 MCP 服务器为 agent 扩展浏览器自动化等工具能力
- 按规则将简单问题路由到更便宜的模型以降低成本

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L28: **PicoClaw** is an ultra-lightweight personal AI assistant written entirely in **Go** — not a fork of OpenClaw, Nan
> L55: |💬 **19+ chat channels** Telegram, Discord, Slack, WhatsApp, Matrix, WeChat, and many more.|🔗 **30+ providers** Ope
> L171: **Getting started:** open the Web UI, then **1)** configure a provider (add your LLM API key) → **2)** configure a

## 星数曲线

```mermaid
xychart-beta
    title "afjcjsbx/picoclaw 星数(近 15 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30"]
    y-axis "stars" 35 --> 71
    line [39, 43, 47, 38, 47, 50, 51, 54, 57, 60, 62, 63, 64, 68, 68]
```

2026-10-28 39 → 2026-11-30 68（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0126dbe220f5` · [字段定义](../../DATASET.md)*
