# ThinkInAIXYZ/deepchat

⭐ 6,446 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/ThinkInAIXYZ/deepchat) · [官网](https://deepchat.thinkinai.xyz/) · 组织维护 · 中文 README

**本地优先的开源 AI Agent 桌面客户端，聚合模型、MCP、Skills 与远程控制**

基于 Electron 的跨平台桌面应用，将云端 LLM API 与本地 Ollama 模型统一接入，提供 Agent 会话、MCP 服务管理、可安装的 Skills、ACP agent 集成，以及通过 Telegram、飞书、QQBot、Discord、微信 iLink 远程控制会话。会话遵循 Tape.systems 理念，保留可恢复、可追溯的工作历史。通过 GitHub Releases、官网或 Homebrew 分发 Windows/macOS/Linux 安装包；Linux 上 OCR 与云备份功能依赖 glibc 2.38 与对应 libstdc++ 版本。采用 Apache License 2.0。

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

- 统一管理云端 LLM 与本地 Ollama 模型，含模型下载/部署图形化管理
- 完整 MCP 支持：Resources/Prompts/Tools、多种传输方式、一键安装
- Skills 可从文件夹/ZIP/URL 安装，并可与 Claude Code、Cursor 等工具互通导入导出
- 通过 Telegram/飞书/QQBot/Discord/微信 iLink 远程绑定并控制会话

## 适用场景

- 在单一桌面应用中同时使用云端 API 与本地模型对话
- 为会话安装领域 Skills 做代码审查、文档、Office/PDF 处理
- 离开电脑时通过消息应用远程操控桌面上的 agent 会话
- 以图形界面管理本地 Ollama 模型的下载与运行

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  DeepChat - Open-Source Local-First AI Agent Desktop Client
> L5:  DeepChat is an open-source, local-first AI agent desktop client with rich agent capabilities, designed around the T
> L24: DeepChat is a powerful open-source, local-first AI agent desktop client that brings together models, tools, Skills,

## 星数曲线

```mermaid
xychart-beta
    title "ThinkInAIXYZ/deepchat 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 6402 --> 6450
    line [6407, 6406, 6407, 6409, 6410, 6407, 6409, 6412, 6414, 6413, 6417, 6422, 6426, 6428, 6429, 6431, 6435, 6440, 6443, 6442, 6440, 6442, 6445, 6446]
```

2026-11-19 6,407 → 2026-12-18 6,446（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `6437eb80c0c9` · [字段定义](../../DATASET.md)*
