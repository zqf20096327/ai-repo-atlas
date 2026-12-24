# rohitg00/agentmemory

⭐ 31,067 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护 · 中文 README

**给 AI 编码代理提供本地持久化记忆的服务与工具**

AgentMemory 为编码代理提供本地优先的持久化记忆：通过 MCP 工具（54 个）、自动 hooks（12 个）与 REST API 捕获编码会话，将决策与修复记录保存为可检索内容，并支持跨代理（如 Claude Code 与 Codex 之间）召回。关键词检索无需 API key（BM25），语义检索需配置嵌入提供方，首个本地嵌入模型下载后在设备上运行。数据默认留在本机，API 与查看器默认绑定 loopback。要求 Node.js 20+，通过 npx 完成安装配置。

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

- 54 个 MCP 工具与 12 个自动 hooks，会话捕获含密钥清洗与离线回放
- 无 API key 时用 BM25 关键词检索；可切换本地嵌入（Xenova/all-MiniLM-L6-v2）实现语义召回
- 一个本地记忆服务可被多个代理/客户端共享，支持 workspace 权限隔离
- 内置查看器可浏览、编辑、导出与删除记忆，并构建知识图谱

## 适用场景

- 让不同编码代理共享同一份项目决策与历史记录
- 代理重启后继续找回此前的经验教训与会话交接
- 在本机离线环境中保存和检索代理记忆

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 30499 --> 31118
    line [30550, 30588, 30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901, 30911, 30933, 30952, 30974, 30992, 31008, 31027, 31040, 31059, 31067]
```

2026-11-25 30,550 → 2026-12-24 31,067（+517）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `7e36822c5cca` · [字段定义](../../DATASET.md)*
