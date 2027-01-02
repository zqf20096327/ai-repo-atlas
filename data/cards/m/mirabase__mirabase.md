# mirabase/mirabase

⭐ 2,286 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/mirabase/mirabase) · [官网](https://mirabase.io) · 组织维护 · 中文 README

**为 AI agent 提供跨会话共享的文件、知识与长期记忆系统**

开源的 agent 上下文系统：将版本化文件、可检索知识库和长期记忆放在同一 Space 中，Context Compiler 按任务编译出带引用、受 token 预算约束的上下文包。文件每次修改生成不可变版本，可 diff 与回滚；记忆提取自文件与对话并引用来源句，文件变更后自动更新。通过 MCP、REST API 或 TypeScript/Python/Go SDK 接入，可自托管或使用 Mirabase Cloud，Apache-2.0 许可。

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

- 版本化文件系统：每次修改生成不可变版本，支持 diff、回滚与 If-Match 并发保护
- Context Compiler 按任务生成带来源引用、受 token 预算约束的上下文包
- 多 agent 共享一个 Space：Claude Code、Codex、Cursor 等 MCP 客户端读写同一数据
- 提供 MCP server、CLI、三语言 SDK 及 LangChain/LlamaIndex 等框架集成包

## 适用场景

- 让 Claude Code、Codex、Cursor 跨会话共享项目文件与记忆
- 为自建 agent 或聊天产品提供统一的文件、搜索与记忆 API
- 文件变更后让多个 agent 读取到一致的事实并给出引用

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Files in. Context out. Mirabase is an open-source context system for AI agents.** It keeps versioned files, search
> L5: - **Who it is for:** People who want coding agents (Claude Code, Codex, Cursor) to share project files and memory ac
> L130: Mirabase plugs into the agents, chat apps, workspaces and frameworks you already use. Each connects over MCP, the 

## 星数曲线

```mermaid
xychart-beta
    title "mirabase/mirabase 星数(近 22 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 2419
    line [78, 91, 113, 149, 189, 243, 311, 472, 641, 914, 1036, 1092, 1218, 1290, 1433, 1626, 1709, 1796, 2057, 2139, 2207, 2207]
```

2026-12-10 78 → 2027-01-02 2,207（+2,129）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c1393f0d3aa6` · [字段定义](../../DATASET.md)*
