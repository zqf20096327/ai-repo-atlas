# FalkorDB/Auryn

⭐ 486 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**为编码 agent 构建本地代码图谱并经 MCP 查询调用关系**

FalkorDB 出品的 CLI 工具：将代码库索引为 FalkorDB 图谱（函数/类/端点及 CALLS 等边），本机运行、无需账号/API key/遥测。通过 auryn install 自动注册 MCP server 到检测到的 agent，提供 locate/related/path_between/run_cypher 等 MCP 工具，答案带 file:line 引用；支持语义检索（向量索引）、Git 历史与 GitHub issue/PR 采集（默认关闭）、impact_of_diff 与可达 CVE 查询（需开启 AURYN_MCP_TOOLS=all）。支持 16 种语言；本地内嵌 FalkorDB 仅限 Apple 芯片 macOS 或 glibc≥2.34 的 Linux，其他平台需指向远程 FalkorDB。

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

- 跨仓库/跨语言调用关系追踪，答案带 file:line 引证（16 种语言）
- MCP 工具集：locate/related/path_between/语义检索/只读 Cypher
- 本机内嵌 FalkorDB（进程内无守护进程），无需账号、API key、遥测
- 自动注册 MCP server 与 hooks 到 Claude Code/Codex/Cursor 等多 agent

## 适用场景

- 改动共享函数前查询直接与间接调用方
- 评估 diff 会影响到哪些端点与调用链
- 在不熟悉的代码库中追问请求从入口到数据库的路径

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: Auryn builds a graph of your code, on your machine.
> L72: It then registers the `auryn` MCP server with every agent it detects (Claude Code, Codex, GitHub Copilot and Cursor
> L143: `AURYN_MCP_TOOLS=all` adds the natural-language `ask` tool, `ingest_repository` (build from a git repo: a local pa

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `588d35a24af2` · [字段定义](../../DATASET.md)*
