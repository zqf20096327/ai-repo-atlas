# ThinkInAIXYZ/deepchat

⭐ 6,464 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ThinkInAIXYZ/deepchat) · [官网](https://deepchat.thinkinai.xyz/) · 组织维护 · 中文 README

**开源本地优先 AI Agent 桌面客户端：整合模型、MCP 与 Skills**

基于 Electron 的跨平台 AI 助手桌面客户端，将云端 API 模型与本地 Ollama 模型统一接入，会话遵循 Tape.systems 理念保存可恢复、可追溯的工作记录。功能包括 MCP 服务管理（多种传输方式）、可安装/导入导出的 Skills、ACP 兼容 Agent 以模型形式接入，以及通过 Telegram、飞书、QQBot、Discord、微信 iLink 远程控制会话。提供 Windows/macOS/Linux 安装包，Apache 2.0 协议，本地数据存储并支持网络代理。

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

- 统一接入 40+ 云端模型提供商与本地 Ollama，含 Ollama 模型下载/部署管理
- 完整 MCP 支持：Resources/Prompts/Tools、StreamableHTTP/SSE/Stdio 传输、一键安装
- Skills 按 Agent Skills 规范安装，可与 Claude Code、Cursor 等工具互导
- 通过 Telegram/飞书/QQBot/Discord/微信 iLink 远程绑定并控制桌面会话

## 适用场景

- 在桌面端统一使用多个云端与本地模型对话
- 通过消息应用远程操控家里电脑上的 AI 会话
- 为对话安装领域 Skills 处理文档、代码审查等任务
- 接入 ACP 兼容的编码 Agent 并在界面内查看计划与工具调用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  DeepChat - Open-Source Local-First AI Agent Desktop Client
> L5:  DeepChat is an open-source, local-first AI agent desktop client with rich agent capabilities, designed around the T
> L24: DeepChat is a powerful open-source, local-first AI agent desktop client that brings together models, tools, Skills,

## 星数曲线

```mermaid
xychart-beta
    title "ThinkInAIXYZ/deepchat 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6402 --> 6467
    line [6410, 6407, 6409, 6412, 6414, 6413, 6417, 6422, 6426, 6428, 6429, 6431, 6435, 6440, 6443, 6442, 6440, 6442, 6445, 6446, 6450, 6454, 6457, 6458, 6462]
```

2026-11-25 6,410 → 2026-12-24 6,462（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `49199b218f19` · [字段定义](../../DATASET.md)*
