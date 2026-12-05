# Mazees/mark-agent

⭐ 46 · JavaScript · AGPL-3.0 · 推送 2026-11-08 · [GitHub](https://github.com/Mazees/mark-agent) · 个人维护

**本地运行的个人 AI 伴侣助手，带长期记忆与多 Agent 自动化**

运行在本地环境的个人 AI 助手应用，采用 Node.js 核心 + React 19/Vite 7 WebUI 架构，界面通过 Microsoft Edge App Mode 呈现并附 CLI 监视器。核心机制包括：基于 SQLite 与本地 embedding（Transformers.js，384 维）的 Vector Memory 长期记忆与 RAG、ReAct 循环的 Agentic Planning、多 Minibot 并行子代理引擎、基于 C#/PowerShell daemon 的 Windows 桌面自动化、puppeteer-core 多会话浏览器自动化，以及 Telegram Bot 远程控制。针对 Windows 10/11 64-bit 优化，本地运行优先隐私，亦可接 Cloud API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Vector Memory 长期记忆与离线 RAG，本地 embedding 无外部 API 依赖
- 多 Minibot 并行子代理引擎与持久化任务工作流（SQLite checkpoint）
- Windows 桌面自动化（UIAutomation + C# daemon）与多会话浏览器控制
- 内建 Google Gemini 引擎免 API Key，可切换 DeepSeek/LM Studio/Groq/Cerebras

## 适用场景

- 在本地管理日程、邮件、网盘等 Google Workspace 事务
- 让 AI 代理自动化操作 Windows 桌面与浏览器完成任务
- 通过 Telegram 远程控制家中电脑
- 整理与检索长期对话记忆与本地工作区文件

## 场景标签

`AI 助手` `Agent 记忆` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: > Lebih dari sekadar chatbot kaku, Mark adalah _Personal AI OS Companion_ yang berjalan di ekosistem lokal Anda—dil
> L38: - **Multi AI Provider (Built-in Gemini / DeepSeek / Local / Cloud):** Mark hadir dengan **Google Gemini Engine (Gra

## 星数曲线

```mermaid
xychart-beta
    title "Mazees/mark-agent 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-18", "2026-12-02", "2026-12-05"]
    y-axis "stars" 42 --> 47
    line [43, 44, 45, 46, 46]
```

2026-11-02 43 → 2026-12-05 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `156077c888fb` · [字段定义](../../DATASET.md)*
