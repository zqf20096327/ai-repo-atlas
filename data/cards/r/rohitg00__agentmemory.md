# rohitg00/agentmemory

⭐ 31,184 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护

**为 AI 编码 agent 提供本地持久化记忆的 MCP 服务器**

AgentMemory 是一个本地优先的 agent 记忆服务器：通过 54 个 MCP 工具与 12 个自动 hook 捕获编码会话，将决策与修复记录保存为可检索记忆，供 Claude Code、Codex、GitHub Copilot CLI 等多个客户端共享调用。默认无外部数据库，关键词检索走 BM25 且无需 API key；配置本地嵌入模型后可启用语义检索，推理在本机运行。数据存储在平台数据目录，提供 live viewer 浏览、编辑与删除记忆，支持 REST API、多实例与 Docker Sandbox 套件。安装依赖 Node.js 20+，通过 npx 一键配置。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.8 天,年发版 52,50 位贡献者
- 涨星:近 1 天 **+52**(自 20261016 起算)
- 安装:npm 包 `@agentmemory/agentmemory` 月下载 35,160
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 54 个 MCP 工具 + 12 个自动 hook，本地优先、默认 0 外部数据库
- 无 API key 的 BM25 关键词检索，可切换本地嵌入（Xenova/all-MiniLM-L6-v2）做语义检索
- 支持 30+ 客户端接入（Claude Code/Codex/Copilot CLI/Devin/Zed/Aider 等）
- 自带 live viewer 浏览/编辑/导出记忆，支持知识图谱构建与多实例

## 适用场景

- 让 Claude Code 保存的决策在 Codex 中继续召回
- 多 agent 共享同一份项目历史与经验教训
- 离线/无 API key 环境下对会话记录做可复现检索
- 在沙箱中运行带记忆的编码 agent

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18:  AgentMemory gives AI agents persistent, local-first memory.
> L96: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L171: Browse agent and client setup guides or use the JSON catalog to find the right command and where to run it. The co

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 30621 --> 31235
    line [30672, 30700, 30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901, 30911, 30933, 30952, 30974, 30992, 31008, 31027, 31040, 31059, 31067, 31098, 31117, 31129, 31145, 31184]
```

2026-12-01 30,672 → 2026-12-30 31,184（+512）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7f206594d2d2` · [字段定义](../../DATASET.md)*
