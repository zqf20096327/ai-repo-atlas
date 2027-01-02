# radpy-v4/mindmap-design

⭐ 36 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/radpy-v4/mindmap-design) · [官网](https://radpy-v4.github.io/mindmap-design/) · 个人维护

**把代码库或 Markdown 大纲转为离线交互式 HTML 思维导图的 CLI/MCP 工具**

Python CLI 与 MCP 服务器：通过 AST/CFG 静态扫描 Python 等多语言代码库，生成自包含离线 HTML（架构图、流程图、审计报告）与 code_graph.json、static_findings 等中间产物；支持调用者/被调用者查询、Git-diff 影响分析、死代码检查与 Tarjan SCC 循环检测。AI 集成方式：向 AI agent 提供 7 个 MCP 工具做分页审查、生成 AGENTS.md 提示词契约，并可将技能安装到 claude/cursor/antigravity 等 agent。扫描只读文本、不执行代码，生成 HTML 完全离线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python AST/CFG 静态扫描，支持 Python 优先及 JS/TS/Go/Java 等 10+ 语言轻量映射
- 7 个 MCP 工具（build/query/flow/findings/review_context/diff/audit）供 AI agent 调用
- 生成的 HTML 自包含离线，无服务器无云端依赖，需 Python 3.9+
- install-skill 命令向 claude/cursor/antigravity 等 agent 安装技能

## 适用场景

- 给现有代码库生成交互式架构图与调用链流程图
- 让 AI agent 通过 MCP 分页审查静态风险清单并回写 reviews.json
- 做 Git 变更的影响分析与孤儿符号/副作用检查
- 把 Markdown 大纲渲染成带焦点标注的思维导图

## 场景标签

 · 领域:开发者工具/代码分析与可视化

## 证据(README 行号)

> L76: * **MCP server** (`mindmap_build`, `mindmap_query`, `mindmap_flow`, `mindmap_findings`, `mindmap_review_context`, `
> L49: Supported code: **Python-first** (AST, CFG, MCP flow), JavaScript/TypeScript (regex symbols/routes), Go, Java, Kotl

## 星数曲线

```mermaid
xychart-beta
    title "radpy-v4/mindmap-design 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 13 --> 38
    line [15, 17, 18, 24, 29, 30, 36, 36]
```

2026-12-21 15 → 2027-01-02 36（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f8c7f9e66580` · [字段定义](../../DATASET.md)*
