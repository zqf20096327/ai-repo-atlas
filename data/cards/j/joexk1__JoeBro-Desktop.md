# joexk1/JoeBro-Desktop

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/joexk1/JoeBro-Desktop) · [官网](https://joebro.pages.dev) · 个人维护

**Windows/Linux 本地优先的 AI agent 桌面工作区**

Rust 编写的原生桌面应用（egui 自绘界面），将 Claude Code、Codex、OpenCode 会话、自备 API key 的云端模型与 Ollama/LM Studio 本地模型统一到一个工作区：聊天、共享记忆、技能/工具/MCP 服务器池、深度研究、定时任务、CalDAV 日历与文档编辑。数据留在本地，无账号无遥测；Cloak Mode 在请求发出前遮蔽密钥等敏感信息。GPLv3，Windows/Linux 均有安装包，需 Python 3.10+ 供内置后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude Code、Codex、OpenCode 会话以侧边栏实时聊天呈现，可就地答复权限询问
- 本地模型（Ollama/LM Studio）与任意 API key 模型作为 agent 接入，可中途切换模型
- 所有 agent 共享的本地记忆库，经 MCP 读写并标注来源
- Night Shift 夜间以独立 git 分支运行编码任务并生成 diff 审查卡片

## 适用场景

- 同时使用多个 AI 编码工具并希望集中在一个桌面工作区管理
- 让多个 agent 共享同一份本地项目记忆
- 夜间批量排队编码任务，早上审查 diff 结果

## 场景标签

`编码 Agent` `AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: JoeBro Desktop is a free, open-source, local-first workspace for your AI agents on Windows and Linux. It is the sam
> L15: Inside it: Claude Code, Codex and OpenCode sessions, your own API keys and local models (Ollama, LM Studio) as agen
> L57: |Coding agents|Claude Code, Codex and OpenCode, shown as live chats in the sidebar, with their questions answered i

## 星数曲线

```mermaid
xychart-beta
    title "joexk1/JoeBro-Desktop 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `ffa826b118d1` · [字段定义](../../DATASET.md)*
