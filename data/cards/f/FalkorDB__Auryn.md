# FalkorDB/Auryn

⭐ 445 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**给编码 agent 提供可查询代码图库的 MCP 工具**

Auryn 将代码库解析为 FalkorDB 中的代码图（函数、类型、表、端点及 CALLS/EXTENDS/READS 等边），编码 agent 通过 MCP 查询该图，获得带文件与行号引用的调用关系、影响面与跨语言路径。支持 16 种语言加 SQL/Oracle，提供嵌入式本地运行（无需独立服务器）、增量重同步与语义搜索。定位为 agent 的基础设施：以 pip 包和 CLI 形式分发，通过 auryn install 注册 MCP server 到检测到的 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将代码库构建为 FalkorDB 代码图，agent 经 MCP 查询并引用 file:line
- 支持 16 种语言加 SQL/Oracle，单次 ingest 自动检测
- 增量重同步：仅重解析变更文件（README 称 Django 上约 150x 于全量）
- 本地解析、无托管服务、无遥测，读操作仅限只读 Cypher

## 适用场景

- 让编码 agent 回答谁调用了这个函数、改动影响哪些代码
- 跨仓库、跨语言追踪一次请求的完整调用路径
- 在重构前评估改动的波及范围

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L5: Auryn turns any codebase into a queryable codegraph in FalkorDB.
> L17: **Claude Code** &nbsp;·&nbsp; **Codex** &nbsp;·&nbsp; **Cursor** &nbsp;·&nbsp; **Windsurf** &nbsp;·&nbsp; **GitHub 
> L37:     A -- MCP tools --> M[Auryn]
> L81: This asks for a FalkorDB backend, **local** (bundled server, starts on demand) or **remote** (host, port, credentia

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 11 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 344 --> 454
    line [353, 354, 385, 389, 396, 397, 400, 402, 403, 406, 445]
```

2026-11-15 353 → 2026-12-05 445（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9d52d24c8bc4` · [字段定义](../../DATASET.md)*
