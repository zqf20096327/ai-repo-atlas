# afjcjsbx/picoclaw

⭐ 83 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/afjcjsbx/picoclaw) · [官网](https://afjcjsbx.github.io/picoclaw/) · 组织维护 · 中文 README

**Go 编写的自托管超轻量个人 AI 助手，面向 RISC-V/SBC/嵌入式设备**

以单个 Go 静态二进制运行的个人 AI 助手（fork 自 sipeed/picoclaw 并活跃维护），宣称占用 10–20 MB 内存、秒级启动，可在 10 美元级硬件上运行。通过 model_list 配置接入 30+ LLM 提供商（含本地模型），支持 19+ 聊天渠道（Telegram/Discord/Slack/微信等）、MCP 服务器接入、插件系统、A2A 代理互通、视觉多模态管线、基于规则的模型路由和内置 Seahorse SQLite 记忆系统，并提供 Web UI 启动器与 Docker 部署方式。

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

- 单静态二进制（48.1 MiB），支持 RISC-V/ARM/MIPS/x86-64/LoongArch
- 接入 30+ LLM 提供商与 19+ 聊天渠道
- MCP 原生与 Agent Plugins 插件打包机制
- 可裁剪构建：no_seahorse/no_mcp 等编译标签减小体积

## 适用场景

- 在树莓派或 RISC-V 开发板上自托管聊天助手
- 通过 Telegram/Discord/微信等渠道接入统一的 LLM 机器人
- 用 MCP 服务器和插件扩展 agent 的工具能力
- 以规则路由把简单请求分流到更便宜的模型

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L28: **PicoClaw** is an ultra-lightweight personal AI assistant written entirely in **Go** — not a fork of OpenClaw, Nan
> L55: |💬 **19+ chat channels** Telegram, Discord, Slack, WhatsApp, Matrix, WeChat, and many more.|🔗 **30+ providers** Ope
> L179: **Getting started:** open the Web UI, then **1)** configure a provider (add your LLM API key) → **2)** configure a

## 星数曲线

```mermaid
xychart-beta
    title "afjcjsbx/picoclaw 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 67 --> 84
    line [68, 69, 70, 71, 72, 74, 75, 76, 77, 78, 81, 82, 83, 83]
```

2026-11-27 68 → 2026-12-26 83（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `49be3b790f3c` · [字段定义](../../DATASET.md)*
