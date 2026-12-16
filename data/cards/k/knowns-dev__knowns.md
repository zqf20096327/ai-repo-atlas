# knowns-dev/knowns

⭐ 261 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/knowns-dev/knowns) · [官网](https://knowns.sh) · 组织维护

**为 AI 编码助手提供项目任务/文档/记忆的结构化上下文层**

Knowns 是一个本地优先的项目上下文层与本地 AI worker 工作区：将任务、文档、规格、验收标准与记忆存为仓库内 .knowns/ 目录下的 markdown 文件，通过 CLI 与 MCP 服务器暴露给 AI 编码助手读取，减少每次会话重复粘贴上下文。提供 macOS/Windows 桌面应用（Tauri）与 CLI，可在隔离 git worktree 中启动并监督 Claude Code、Codex、Antigravity 等本地 CLI agent。默认搜索为零依赖 BM25 + 知识图谱，语义 RAG 为可选配置，数据本地存储于 SQLite，无需云服务。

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

- 通过 CLI 与 MCP 向 AI 助手提供任务、文档、规格与三层记忆的持久化访问
- 本地 AI worker：在隔离 git worktree 中启动并监督 Claude Code/Codex/Antigravity 等 CLI agent
- 默认离线 BM25 + 知识图谱搜索，可选接入 OpenAI 兼容 embedding 端点的语义 RAG
- 桌面应用与 Web UI 提供看板、实时终端与知识图谱可视化

## 适用场景

- 让 AI 编码助手跨会话记住项目架构、约定与验收标准
- 在本地并行运行多个 AI agent 处理看板任务并实时干预
- 用 markdown 文件在仓库中维护团队文档与规格供 AI 读取

## 场景标签

`Agent 记忆` `编码 Agent` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L67: Knowns is a **local-first project context layer and local AI worker workspace** for AI-native development.
> L69: It stores your project knowledge in structured, AI-readable files — exposed to AI assistants through CLI and MCP (M

## 星数曲线

```mermaid
xychart-beta
    title "knowns-dev/knowns 星数(近 9 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-06", "2026-12-13", "2026-12-16"]
    y-axis "stars" 250 --> 262
    line [251, 252, 253, 254, 256, 257, 258, 259, 261]
```

2026-11-17 251 → 2026-12-16 261（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d8514270ee44` · [字段定义](../../DATASET.md)*
