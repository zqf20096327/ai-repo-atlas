# FalkorDB/Auryn

⭐ 486 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**给编码 Agent 提供本地代码图查询与调用链溯源的工具**

Auryn 由 FalkorDB 开发，将代码库索引为 FalkorDB 图数据库中的 codegraph，供编码 Agent 通过 MCP 查询，返回带文件与行号的调用链、类型关系与变更影响，支持 16 种语言。本地嵌入式运行，无需账号、API key 或遥测；`auryn install` 一次注册即向检测到的 Agent 挂载 MCP 服务器，并支持 commit/save/manual 三种图刷新策略，可选收集 Git 历史与 GitHub issues/PR。自带可视化 viewer 与示例应用；限制：小项目收益有限，接口、生成文件或事件路径上的链接可能缺失。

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

- 将代码库构建为本地 FalkorDB codegraph，Agent 经 MCP 查询并返回 file:line 引用
- 提供 locate/related/path_between/impact_of_diff 等 MCP 工具与只读 Cypher 查询
- 自动向 Claude Code、Codex、Cursor、GitHub Copilot 等注册 MCP 服务器，Aider 以 conventions 文件方式接入
- 本地运行：无账号、无 API key、无遥测，附嵌入式 FalkorDB 与图形 viewer

## 适用场景

- 改动共享函数前让 Agent 列出全部直接与间接调用方
- 合并 PR 前评估分支 diff 的影响范围
- 在陌生代码库中让 Agent 解释请求从端点到数据库的路径
- 本地可视化浏览代码符号之间的调用与包含关系

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: ### Give your coding agent a map of your&nbsp;code
> L8: Your agent asks the graph and answers with file and line, instead of reading its way through the repo.
> L72: It then registers the `auryn` MCP server with every agent it detects (Claude Code, Codex, GitHub Copilot and Cursor

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 398 --> 494
    line [406, 445, 453, 455, 463, 468, 470, 474, 475, 477, 478, 480, 482, 483, 484, 485, 486, 486]
```

2026-12-03 406 → 2027-01-01 486（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `dca8060a2701` · [字段定义](../../DATASET.md)*
