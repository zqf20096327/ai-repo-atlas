# AmnesiaCode888/Zipply

⭐ 26 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/AmnesiaCode888/Zipply) · [官网](https://t.me/zipplyai) · 个人维护

**给开发者的桌面自主 AI 编码工作区**

基于 Electron/TypeScript 的桌面 AI 编码工作区，agent 可读取、搜索、编辑文件并运行命令（带命令审批），提供集成终端与变更面板。接入 Zipply Cloud、OpenRouter、Anthropic 及 OpenAI 兼容端点；支持 MCP 服务器管理与插件、BM25+向量/AST 混合代码索引检索、语音助手与离线唤醒词、Telegram bot 远程控制、内置多格式文件查看器、检查点与消息回退，会话本地存储，provider 密钥用 Electron safeStorage。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 文件读写/搜索/命令执行，带命令审批与访问模式
- MCP 服务器连接管理与 schema 清洗、工具搜索、信任策略
- BM25 + 向量/AST 混合代码索引检索与项目记忆
- 本地 STT、Silero VAD、离线唤醒词的语音助手与系统托盘浮层

## 适用场景

- 在桌面端通过对话让 agent 修改项目文件并运行命令
- 为项目接入多 provider 模型与 MCP 工具
- 多格式文档/笔记本在应用内直接预览
- 通过 Telegram 远程查看与操作 Zipply 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  **Autonomous Desktop AI Coding Workspace**
> L15:  Desktop AI coding workspace with file tools, command approvals, an integrated terminal, and a changes panel.
> L46: - **Chats and models.** Zipply connects to Zipply Cloud, OpenRouter, Anthropic, or OpenAI-compatible servers. Setti
> L47: - **Project work.** The agent reads, searches and edits files, runs commands, asks questions and follows the select

## 星数曲线

```mermaid
xychart-beta
    title "AmnesiaCode888/Zipply 星数(近 11 点)"
    x-axis ["2026-10-21", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 28
    line [5, 16, 17, 18, 20, 21, 22, 24, 25, 26, 26]
```

2026-10-21 5 → 2026-12-26 26（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ddc74cb38670` · [字段定义](../../DATASET.md)*
