# afjcjsbx/picoclaw

⭐ 75 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/afjcjsbx/picoclaw) · [官网](https://afjcjsbx.github.io/picoclaw/) · 组织维护 · 中文 README

**面向 RISC-V 与嵌入式设备的自托管轻量个人 AI 助手**

用 Go 编写的个人 AI 助手，单个静态二进制可在 RISC-V、ARM、MIPS、x86-64、LoongArch 上运行，README 标称占用 10–20 MB 内存、启动小于一秒。通过 model_list 配置接入 30+ LLM 提供商（含本地模型），支持 19+ 聊天渠道（Telegram、Discord、Slack、微信等）、MCP 服务器接入、A2A agent 互调、多模态图像输入、规则式模型路由与内置 SQLite 记忆系统（Seahorse），并以 Web UI 启动器提供浏览器端配置与对话界面。本仓库为 sipeed/picoclaw 的社区维护 fork。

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

- 单二进制覆盖 RISC-V/ARM/MIPS/x86-64/LoongArch，10–20 MB 内存运行
- 30+ LLM 提供商与 19+ 聊天渠道接入
- MCP 原生支持与 Agent Plugins 打包机制
- A2A 1.0 协议的 agent 互调

## 适用场景

- 在树莓派、$10 级开发板等低配硬件上自托管 AI 助手
- 通过 Telegram/微信等聊天渠道接入个人助手
- 按查询复杂度路由到不同成本的模型
- 让多个 agent 通过 A2A 协议互相调用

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
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-17"]
    y-axis "stars" 52 --> 77
    line [54, 57, 60, 62, 63, 64, 68, 69, 70, 71, 72, 74, 75, 75]
```

2026-11-18 54 → 2026-12-17 75（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `71c01a8c5188` · [字段定义](../../DATASET.md)*
