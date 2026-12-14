# rohitg00/agentmemory

⭐ 30,911 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护 · 中文 README

**给 AI 编码 agent 提供跨会话持久记忆的本地服务器**

在编码 agent 与模型之间增加一层记忆基础设施：通过 hooks、MCP 与 REST API 捕获会话事件，存储决策与修复记录，供后续会话经 BM25 或嵌入检索召回。提供 54 个 MCP 工具、12 个自动 hooks、本地 viewer 查看与编辑记忆，数据默认存于本机文件，无需外部数据库。Node.js 20+ 运行，经 npx 安装配置；语义检索需配置嵌入 provider 或启用本地嵌入模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.8 天,年发版 52,50 位贡献者
- 涨星:近 1 天 **+52**(自 20261016 起算)
- 安装:npm 包 `@agentmemory/agentmemory` 月下载 35,160
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 54 个 MCP 工具与 12 个自动 hooks，支持 25+ 编码 agent 接入
- 无 API key 的 BM25 关键词召回，本地嵌入可选语义搜索
- Rust 引擎 + 多语言 worker 架构，REST API 支持任意 HTTP 客户端
- 本地 viewer 检查、编辑、导出与删除记忆

## 适用场景

- 让 Claude Code、Cursor 等工具共享同一份项目记忆
- 新会话自动召回历史决策与经验教训
- 离线环境下不依赖模型 API 做关键词记忆检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Persistent memory for Claude Code, GitHub Copilot CLI, Cursor, Gemini CLI, Codex CLI, Hermes, OpenClaw, pi, Oh My P
> L75: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L148: agentmemory works with any agent that supports hooks, MCP, or REST API. All agents share the same memory server.

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 30329 --> 30953
    line [30381, 30407, 30428, 30452, 30469, 30499, 30519, 30535, 30550, 30588, 30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901]
```

2026-11-15 30,381 → 2026-12-14 30,901（+520）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `fec5cbbb64fb` · [字段定义](../../DATASET.md)*
