# radpy-v4/mindmap-design

⭐ 30 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/radpy-v4/mindmap-design) · [官网](https://radpy-v4.github.io/mindmap-design/) · 个人维护

**把代码库或 Markdown 大纲转为离线交互式 HTML 思维导图的 CLI 工具**

Python CLI 工具（含 MCP server），指向任意代码库即生成自包含的离线 3-tab HTML：思维导图、架构图与控制流图，并输出模块级 Markdown 文档与 code_graph.json。支持 Python 深度 AST 分析及 JS/TS、Go、Java 等语言的轻量映射。面向开发者：提供 query callers/tests_for 影响面查询、静态 bug 风险候选检测、AI 审核层（reviews.json/审计报告）与 MCP 7 个工具，主打为 AI coding agent 提供低 token 的代码上下文。仅依赖 Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令生成自包含离线 HTML（思维导图/架构图/流程图三视图）
- MCP server 暴露 7 个工具，输出结构化 JSON，单次调用硬上限 16,000 字符
- 静态检测 bug 风险候选（吞异常、不可达代码、死循环风险等）
- 支持为 Claude/Cursor/Antigravity 等 agent 一键安装技能包

## 适用场景

- 改动代码前用 query callers 查看影响面
- 为 IDE 中的 AI agent 提供代码库结构上下文以省 token
- 对新仓库做架构理解与 onboarding
- 把 Markdown 研究笔记渲染成思维导图

## 场景标签

 · 领域:开发者工具/代码可视化

## 证据(README 行号)

> L5: **One command. Self-contained HTML. No server, no cloud, no dependencies.**
> L90: * **MCP server** (any MCP-capable IDE/agent): `python -m mindmap_design.mcp_server` (or `uvx --from mindmap-design 

## 星数曲线

```mermaid
xychart-beta
    title "radpy-v4/mindmap-design 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 14 --> 31
    line [15, 17, 18, 24, 29, 30, 30]
```

2026-12-21 15 → 2026-12-28 30（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cbc577d97db1` · [字段定义](../../DATASET.md)*
