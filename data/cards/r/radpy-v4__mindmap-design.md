# radpy-v4/mindmap-design

⭐ 29 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/radpy-v4/mindmap-design) · [官网](https://radpy-v4.github.io/mindmap-design/) · 个人维护

**把代码库或 Markdown 大纲生成离线交互式 HTML 思维导图与架构图的 CLI/MCP 工具**

面向开发者与 AI coding agent 的 Python CLI：扫描代码库后生成自包含的 3 标签页离线 HTML（思维导图/架构图/控制流图），无需服务器与云端，另渲染任意 Markdown 大纲。支持 Python 深度 AST 分析、JS/TS 正则符号提取及多语言轻量映射；提供 callers/tests_for/trace 影响面查询、静态缺陷信号与架构审计，通过 MCP server（7 个工具）向 agent 输出带类型 JSON 并限制单次输出长度以控制 token 消耗。限制：主要面向 100–5,000+ 文件仓库，bug 确认需外部 AI review 层。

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

- 一条命令生成自包含离线 HTML（思维导图/架构图/流程图三视图）
- MCP server 提供 7 个工具，输出结构化 JSON 并带 16,000 字符 token 上限
- Python 深度 AST 分析，JS/TS 正则符号，另有 7 种语言轻量映射
- 静态缺陷候选信号（SWALLOWED_EXCEPTION、UNREACHABLE_CODE 等）与增量缓存

## 适用场景

- 离线理解大型代码库的模块结构与依赖关系
- 改代码前用 callers/trace 查询调用方评估影响面
- 给 AI coding agent 提供精简代码上下文以减少 token 消耗
- 把研究笔记或方案 Markdown 大纲转成思维导图

## 场景标签

 · 领域:开发者工具/代码可视化

## 证据(README 行号)

> L13: radpy-v4/mindmap-design MCP server
> L88: * **MCP server** (any MCP-capable IDE/agent): `python -m mindmap_design.mcp_server` (or `uvx --from mindmap-design 

## 星数曲线

```mermaid
xychart-beta
    title "radpy-v4/mindmap-design 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 14 --> 30
    line [15, 17, 18, 24, 29]
```

2026-12-21 15 → 2026-12-26 29（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5e0229f497f7` · [字段定义](../../DATASET.md)*
