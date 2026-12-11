# afjcjsbx/picoclaw

⭐ 74 · Go · MIT · 推送 2026-12-09 · [GitHub](https://github.com/afjcjsbx/picoclaw) · [官网](https://afjcjsbx.github.io/picoclaw/) · 组织维护 · 中文 README

**为 RISC-V/嵌入式设备提供的自托管个人 AI 助手（Go）**

以 Go 编写的自托管个人 AI 助手，面向低资源硬件与嵌入式板卡：单二进制运行，README 报告 10–20 MB 内存占用、亚秒级启动。通过 model_list 配置接入 30+ LLM 提供商，支持 19+ 聊天渠道（Telegram、Discord、Slack、微信等）、MCP 服务器接入、插件系统、A2A 代理互调、基于规则的模型路由与内置 SQLite 记忆系统（Seahorse，可用构建标签裁剪）。提供 Web UI 启动器、脚本安装、预编译二进制、源码构建与 Docker 部署。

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

- 30+ LLM 提供商接入，含本地部署（Ollama/vLLM）
- 19+ 聊天渠道与 MCP 服务器原生接入
- A2A 1.0 代理互调与插件打包（技能+MCP）
- 单静态二进制，支持 RISC-V/ARM/MIPS/x86-64/LoongArch

## 适用场景

- 在 $10 级别的旧板卡上跑一个私人 AI 助手
- 通过 Telegram/微信等聊天渠道与助手交互
- 本地自托管模型（Ollama/vLLM）驱动助手
- 用插件扩展技能与浏览器自动化能力

## 场景标签

`AI 助手` `模型网关` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L28: **PicoClaw** is an ultra-lightweight personal AI assistant written entirely in **Go** — not a fork of OpenClaw, Nan
> L55: |💬 **19+ chat channels** Telegram, Discord, Slack, WhatsApp, Matrix, WeChat, and many more.|🔗 **30+ providers** Ope

## 星数曲线

```mermaid
xychart-beta
    title "afjcjsbx/picoclaw 星数(近 15 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-11"]
    y-axis "stars" 48 --> 76
    line [50, 51, 54, 57, 60, 62, 63, 64, 68, 69, 70, 71, 72, 74, 74]
```

2026-11-12 50 → 2026-12-11 74（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c366e9c87c48` · [字段定义](../../DATASET.md)*
