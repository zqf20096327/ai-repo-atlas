# knowns-dev/knowns

⭐ 264 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/knowns-dev/knowns) · [官网](https://knowns.sh) · 组织维护

**为 AI 编码助手提供项目任务/文档/记忆的结构化上下文层**

Knowns 是一个本地优先的项目上下文层与本地 AI worker 工作区：以 markdown 文件形式在仓库的 .knowns/ 目录中存储任务、文档、规格与三层记忆（项目/会话/全局），通过 CLI 与 MCP 协议向 AI 编码助手暴露这些上下文，避免每次会话重复解释架构与约定。附带 macOS/Windows 原生桌面应用（Tauri），支持在隔离 git worktree 中启动并监督 Antigravity、Claude Code、Codex、Devin 等本地 CLI agent，提供看板、多仓库仪表盘与 BM25 离线搜索，语义 RAG 需另行接入 embedding 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 与 CLI 向 AI 助手暴露任务、文档、规格与三层记忆
- 在隔离 git worktree 中启动并监督多个本地 CLI agent（live PTY 与一键接管）
- 默认零依赖 BM25 + 知识图谱离线搜索，可选 OpenAI 兼容 embedding 的本地 SQLite RAG
- 数据为纯 markdown 文件存储于 .knowns/ 目录，可提交 Git、无需云端

## 适用场景

- 让 AI 编码会话延续之前的架构决策与团队约定
- 在看板上给 Claude Code / Codex 等 agent 派任务并监督执行
- 跨多个仓库统一管理 AI 开发任务的进度与健康度

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L67: Knowns is a **local-first project context layer and local AI worker workspace** for AI-native development.
> L69: It stores your project knowledge in structured, AI-readable files — exposed to AI assistants through CLI and MCP (M
> L100: 2. **AI reads it** — through MCP integration or CLI commands, your AI assistant accesses exactly the context it ne

## 星数曲线

```mermaid
xychart-beta
    title "knowns-dev/knowns 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 251 --> 265
    line [252, 253, 254, 256, 257, 258, 259, 261, 262, 264, 264]
```

2026-11-23 252 → 2026-12-22 264（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `92ab50abe0a9` · [字段定义](../../DATASET.md)*
