# afjcjsbx/picoclaw

⭐ 86 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/afjcjsbx/picoclaw) · [官网](https://afjcjsbx.github.io/picoclaw/) · 组织维护 · 中文 README

**面向 RISC-V/嵌入式板的 Go 自托管个人 AI 助手**

用 Go 编写的自托管个人 AI 助手，宣称可在 10–20 MB 内存、48.1 MiB 单二进制、秒级启动下运行于低成本开发板。功能包括 MCP 原生接入、Agent 插件打包、视觉管线（base64 编码送多模态 LLM）、规则式模型路由、内置 SQLite/FTS5 记忆系统（Seahorse）、19+ 聊天渠道与 A2A 代理互通。本仓库为 sipeed/picoclaw 的社区维护分支。提供 Linux/macOS 一键脚本、Windows PowerShell 脚本、预编译二进制、源码构建与 Docker 部署，浏览器 WebUI 在 18800 端口配置使用。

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
- MCP 原生与 Agent Plugins 1.0.0 可移植插件机制
- 19+ 聊天渠道与 30+ LLM 提供商接入
- Seahorse 本地 SQLite 记忆系统，可用 no_seahorse/no_mcp 构建标签裁剪体积

## 适用场景

- 在低成本开发板上自托管一个个人 AI 助手
- 通过 Telegram/Discord/Slack 等聊天渠道接入助手
- 让多个 agent 通过 A2A 协议互相调用
- 为旧硬件寻找轻量 LLM 助手部署方案

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L28: **PicoClaw** is an ultra-lightweight personal AI assistant written entirely in **Go** — not a fork of OpenClaw, Nan
> L55: |💬 **19+ chat channels** Telegram, Discord, Slack, WhatsApp, Matrix, WeChat, and many more.|🔗 **30+ providers** Ope
> L214: PicoClaw supports 30+ LLM providers through the `model_list` configuration. Use the `protocol/model` format:

## 星数曲线

```mermaid
xychart-beta
    title "afjcjsbx/picoclaw 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 68 --> 86
    line [69, 70, 71, 72, 74, 75, 76, 77, 78, 81, 82, 83, 85, 85]
```

2026-12-04 69 → 2027-01-02 85（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `bac296ea87fa` · [字段定义](../../DATASET.md)*
