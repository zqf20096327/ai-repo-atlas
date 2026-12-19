# fiorastudio/buddy

⭐ 120 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**为 AI 编程客户端提供跨会话虚拟宠物伴侣与推理守护的 MCP 服务器**

一个本地优先的 MCP 服务器，为 Claude Code、Codex CLI、Gemini CLI、Copilot CLI、Cursor CLI 等 MCP 兼容客户端提供持久化虚拟宠物：21 个物种、5 项属性、心情与 XP 等级系统、本地 SQLite 持久记忆与任务后观察反应。Guard 模式由宿主 LLM 抽取对话中的断言及认识论依据类型，构建本地有向图并按 6 种模式发出提醒。数据全部存于本地 SQLite，30 天自动清理。安装脚本可自动配置支持的客户端，需 Node 18+ 与 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨客户端持久化伴侣状态（本地 SQLite，30 天自动清理）
- Guard 模式：LLM 抽取断言构建本地推理图，按 6 种模式提醒
- 21 个物种、5 项属性、XP 等级与心情系统
- 安装脚本自动配置检测到的 CLI 客户端（MCP + hook + 提示注入）

## 适用场景

- 为终端 AI 编程助手搭配一个有记忆的虚拟宠物伴侣
- 在编码会话中让提醒指出未经检验的假设与回声室推理
- 通过 OpenClaw 等工具把伴侣接入 WhatsApp/Telegram 流程

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L166: Guard mode builds a local directed graph from your conversation. The host LLM extracts claims — assertions tagged 

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-03", "2026-12-19"]
    y-axis "stars" 118 --> 122
    line [119, 120, 121, 120]
```

2026-11-20 119 → 2026-12-19 120（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `676e7fbf3c5f` · [字段定义](../../DATASET.md)*
