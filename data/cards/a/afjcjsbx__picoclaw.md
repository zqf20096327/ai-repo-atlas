# afjcjsbx/picoclaw

⭐ 85 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/afjcjsbx/picoclaw) · [官网](https://afjcjsbx.github.io/picoclaw/) · 组织维护 · 中文 README

**面向 RISC-V/嵌入式设备的自托管轻量个人 AI 助手**

以 Go 编写的单二进制个人 AI 助手，可在 10 美元级开发板上以 10–20 MB 内存运行。通过 model_list 配置接入 30+ LLM 提供商（含 Ollama/vLLM 本地后端），支持 19+ 聊天通道（Telegram、Discord、Slack、微信等）、MCP 服务器接入、插件打包、多智能体 A2A 调用与基于规则的低成本模型路由。内置 Seahorse 本地 SQLite 记忆系统，可通过构建标签裁剪功能以进一步缩小体积。提供 Web UI 启动器、一键安装脚本、预编译二进制与 Docker 部署。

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

- 单静态二进制（48.1 MiB），10–20 MB 内存、亚秒启动，覆盖 RISC-V/ARM/MIPS/x86-64/LoongArch
- 接入 30+ LLM 提供商，支持 ollama/、vllm/ 本地后端协议
- 19+ 聊天通道与 MCP 原生支持，A2A 1.0 智能体互调
- Seahorse 本地记忆（SQLite+FTS5），可用 no_seahorse/no_mcp 标签裁剪构建

## 适用场景

- 在低成本开发板/旧设备上自托管个人 AI 助手
- 通过 Telegram/微信等聊天软件与本地助手对话
- 用 MCP 与插件扩展智能体能力（如浏览器自动化）

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L28: **PicoClaw** is an ultra-lightweight personal AI assistant written entirely in **Go** — not a fork of OpenClaw, Nan
> L55: |💬 **19+ chat channels** Telegram, Discord, Slack, WhatsApp, Matrix, WeChat, and many more.|🔗 **30+ providers** Ope
> L214: PicoClaw supports 30+ LLM providers through the `model_list` configuration. Use the `protocol/model` format:

## 星数曲线

```mermaid
xychart-beta
    title "afjcjsbx/picoclaw 星数(近 15 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 67 --> 86
    line [68, 69, 70, 71, 72, 74, 75, 76, 77, 78, 81, 82, 83, 85, 85]
```

2026-11-30 68 → 2026-12-29 85（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1b828f3649f2` · [字段定义](../../DATASET.md)*
