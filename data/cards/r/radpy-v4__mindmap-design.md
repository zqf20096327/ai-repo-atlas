# radpy-v4/mindmap-design

⭐ 36 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/radpy-v4/mindmap-design) · [官网](https://radpy-v4.github.io/mindmap-design/) · 个人维护

**把代码库或 Markdown 大纲离线生成交互式 HTML 思维导图的 CLI 与 MCP 工具**

面向开发者与 AI coding agent 的代码可视化工具：扫描项目后生成自包含的离线 3-tab HTML studio（思维导图、架构图、控制流图），无需服务器与云端，支持 Python 深度 AST 分析及 JavaScript/TypeScript/Go 等 8 种语言的轻量映射。通过 MCP server 暴露 7 个工具供 agent 调用，提供影响面查询（callers/tests_for/trace）、静态 bug 风险候选清单与 AI 审核两层流程（reviews.json → audit_report.md），并内置 16,000 字符的输出上限等 token 护栏。也可渲染任意 Markdown 大纲为思维导图。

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

- 生成自包含离线 HTML：Mind Map / Architecture Map / Flow Map 三视图，可搜索可下钻
- MCP server 暴露 7 个工具（build/query/flow/findings/review_context/diff/audit），带类型化 JSON 输出与 16k 字符输出护栏
- 静态分析输出 bug 风险候选（如 SWALLOWED_EXCEPTION、INFINITE_LOOP_RISK），由 AI 审核层验证后生成审计报告与修复计划
- mindmap install-skill 一条命令为 Claude/Cursor/Antigravity 等 agent 安装技能包

## 适用场景

- 改代码前用 mindmap query 查看 caller/test 影响面
- 给 AI coding agent 提供结构化代码上下文以降低 token 消耗
- 离线浏览大型仓库的模块依赖与控制流
- 把研究笔记或方案大纲渲染成思维导图

## 场景标签

 · 领域:开发者工具/代码分析

## 证据(README 行号)

> L90: * **MCP server** (any MCP-capable IDE/agent): `python -m mindmap_design.mcp_server` (or `uvx --from mindmap-design 
> L120: * **No-MCP progressive-disclosure docs (`--docs`):** Even without configuring MCP, `mindmap build --docs` generate

## 星数曲线

```mermaid
xychart-beta
    title "radpy-v4/mindmap-design 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 13 --> 38
    line [15, 17, 18, 24, 29, 30, 36, 36]
```

2026-12-21 15 → 2027-01-01 36（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5bd6afc3b58e` · [字段定义](../../DATASET.md)*
