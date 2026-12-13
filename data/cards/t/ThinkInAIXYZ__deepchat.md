# ThinkInAIXYZ/deepchat

⭐ 6,443 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/ThinkInAIXYZ/deepchat) · [官网](https://deepchat.thinkinai.xyz/) · 组织维护 · 中文 README

**本地优先的开源 AI Agent 桌面客户端，聚合模型、MCP 与 Skills**

基于 Electron 的跨平台桌面应用，将云 API 与本地模型、MCP 服务、可安装 Skills、ACP agent 及长时会话整合在同一客户端。会话遵循 Tape.systems 理念，保留可恢复、可追溯的结构化工作历史并展示 token 预算；支持从 Telegram、飞书、QQBot、Discord、微信 iLink 远程控制会话。提供 Windows 安装包、macOS dmg 与 Homebrew、Linux AppImage/deb。Linux 上内置 OCR 与 S3 备份依赖特定 glibc 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tape & Trace：结构化会话历史支持恢复、续跑与 token 预算检查
- MCP 全支持：Resources/Prompts/Tools、多传输方式与一键安装
- Skills 兼容 Agent Skills 规范，可与 Claude Code、Cursor 等工具互导
- 远程控制：通过 5 类消息应用绑定并操控桌面会话

## 适用场景

- 在一个桌面应用中统一使用云端与本地 Ollama 模型对话
- 为 agent 会话安装可复用的 Skills 处理代码审查、文档等任务
- 离开电脑时通过 Telegram/飞书继续操控桌面上的会话
- 将外部 ACP 编码 agent 接入模型选择器直接使用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  DeepChat - Open-Source Local-First AI Agent Desktop Client
> L24: DeepChat is a powerful open-source, local-first AI agent desktop client that brings together models, tools, Skills,
> L127: - 💻 **Multi-Platform Support**: Windows, macOS, Linux

## 星数曲线

```mermaid
xychart-beta
    title "ThinkInAIXYZ/deepchat 星数(近 23 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13"]
    y-axis "stars" 6386 --> 6448
    line [6391, 6397, 6398, 6403, 6407, 6406, 6407, 6409, 6410, 6407, 6409, 6412, 6414, 6413, 6417, 6422, 6426, 6428, 6429, 6431, 6435, 6440, 6443]
```

2026-11-14 6,391 → 2026-12-13 6,443（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `6c4550ed9a86` · [字段定义](../../DATASET.md)*
