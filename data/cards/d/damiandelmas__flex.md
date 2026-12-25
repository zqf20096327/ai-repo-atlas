# damiandelmas/flex

⭐ 20 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/damiandelmas/flex) · [官网](https://getflex.dev) · 个人维护

**给 coding agent 的本地 SQL/语义检索知识库**

flex 将 coding agent 会话（Claude Code、Codex）、文件夹、仓库等数据源编译为自描述的 SQLite cell，通过一个 MCP 工具供 agent 检索：SQL 预过滤、关键词/语义评分、SQL 组合三段式查询，并可回溯到源证据。默认本地运行，嵌入默认启用（本地 Nomic v1.5 模型，无需 API key）。提供 macOS/Linux 原生安装脚本，Windows 通过实验性 Docker 容器分发，稳定 Windows 支持尚未达成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话/文件夹编译为可移植 SQLite cell，经单一 MCP 工具查询
- SQL 预过滤→关键词/语义评分→SQL 组合的三段检索管线
- 本地嵌入（Nomic v1.5）无需 API key，无嵌入路径不下载模型
- flexvec 支持suppress/diverse/decay/centroid等向量操作符

## 适用场景

- 检索自己过去几周的 coding 会话历史与决策脉络
- 让 agent 定位某个文件的修改来源与完整证据链
- 把 Markdown/Obsidian 仓库编译为结构+语义可查的知识库

## 场景标签

`RAG` `语义搜索` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L9: **Composable retrieval for AI agents.**
> L11: flex compiles coding-agent sessions, folders, repositories, and supported data
> L18: source can support. flex runs locally by default; a hosted retrieval service is not

## 星数曲线

```mermaid
xychart-beta
    title "damiandelmas/flex 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-26 19 → 2026-12-25 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `6be8e28899f1` · [字段定义](../../DATASET.md)*
