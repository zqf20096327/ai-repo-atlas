# asta-nguyen/openez-graph

⭐ 11 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/asta-nguyen/openez-graph) · [官网](https://openez.astalife.co) · 个人维护

**为编码 agent 提供本地代码索引与检索的 MCP 运行时**

将代码库与文档索引到本地 SQLite，通过 MCP 向各类编码 agent 提供 code_query、code_outline、diff_context、graph_neighbors 等检索工具与持久化项目记忆。安装脚本或 npm 分发单个自包含可执行文件（Rust 解析，SQLite 内置），无需 Docker/Postgres/Redis；`openez setup <agent>` 以用户级注册 MCP 服务并写入各 agent 的指令文件，支持 Claude Code、Codex、Gemini CLI、Devin 等 9 种 agent，跨工作区访问需显式开启配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个自包含可执行文件，SQLite 内置，无需 Bun/Node/原生编译
- 9 种编码 agent 的一键 MCP setup 与手动配置示例
- code_query 返回带行号的代码上下文及调用者/被调用者关系
- agent 记忆以 untrustedNote 标记返回并防提示注入式滥用

## 适用场景

- 让编码 agent 检索相关代码而不重复读全文件以节省上下文
- 在多个项目间注册索引并通过 workspaceIds 查询
- 持久化记录技术决策供后续 agent 会话召回

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L9: Local-first code intelligence for coding agents. OpenEZ indexes code and documentation into SQLite, then exposes foc
> L74: Install openez once (above), then run `openez setup <agent>` from the project you want indexed. Setup
> L165: - **One self-contained executable** for Linux (x64, arm64), macOS (Apple Silicon, Intel) and Windows x64, with SQL

## 星数曲线

```mermaid
xychart-beta
    title "asta-nguyen/openez-graph 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-18 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `02b7d474e15b` · [字段定义](../../DATASET.md)*
