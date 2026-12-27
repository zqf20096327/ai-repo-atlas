# afjcjsbx/picoclaw

⭐ 83 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/afjcjsbx/picoclaw) · [官网](https://afjcjsbx.github.io/picoclaw/) · 组织维护 · 中文 README

**面向嵌入式/单板机的轻量自托管个人 AI 助手**

用 Go 编写的个人 AI 助手运行时，主打低资源：10–20 MB 内存、单二进制、亚秒启动，支持 RISC-V、ARM、MIPS、x86-64、LoongArch。通过 model_list 配置接入 30+ LLM 提供商（含 Ollama/vLLM 本地模型），内建 19+ 聊天通道（Telegram/Discord/微信等）、MCP 服务接入、Agent 插件、A2A 协议、基于 SQLite FTS5 的 Seahorse 记忆系统、规则化模型路由与多模态视觉管道。提供脚本安装、预编译二进制、源码构建与 Docker 部署。README 自述非 OpenClaw/NanoBot 的 fork，为 sipeed/picoclaw 的社区延续版本。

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

- 单静态二进制 48.1 MiB，空闲 RSS 37.9 MiB，<1 秒就绪
- 通过 MCP 协议接入外部工具服务器，插件可打包技能与 MCP 服务
- 19+ 聊天通道与 A2A 1.0 agent 间互调
- Seahorse 本地记忆（SQLite FTS5），可用 no_seahorse/no_mcp 构建标签裁剪

## 适用场景

- 在 RISC-V 或旧单板机上跑一个本地个人 AI 助手
- 把 Telegram/微信等聊天渠道接入自选 LLM 提供商
- 用 MCP 服务器（如 Playwright 浏览器自动化）扩展 agent 能力

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L28: **PicoClaw** is an ultra-lightweight personal AI assistant written entirely in **Go** — not a fork of OpenClaw, Nan
> L55: |💬 **19+ chat channels** Telegram, Discord, Slack, WhatsApp, Matrix, WeChat, and many more.|🔗 **30+ providers** Ope
> L179: **Getting started:** open the Web UI, then **1)** configure a provider (add your LLM API key) → **2)** configure a

## 星数曲线

```mermaid
xychart-beta
    title "afjcjsbx/picoclaw 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 67 --> 84
    line [68, 69, 70, 71, 72, 74, 75, 76, 77, 78, 81, 82, 83, 83]
```

2026-11-28 68 → 2026-12-27 83（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5ef71d28390d` · [字段定义](../../DATASET.md)*
