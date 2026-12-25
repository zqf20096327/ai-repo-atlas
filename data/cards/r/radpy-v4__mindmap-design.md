# radpy-v4/mindmap-design

⭐ 24 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/radpy-v4/mindmap-design) · [官网](https://radpy-v4.github.io/mindmap-design/) · 个人维护

**把代码库或 Markdown 大纲生成离线交互式 HTML 思维导图的 CLI + MCP 工具**

Python CLI 与 MCP 服务器：扫描 Python/JS/TS/Go/Java 等代码库，生成自包含的离线三标签 HTML Studio（思维导图、架构图、控制流图），并提供 Markdown 文档、code_graph.json、静态风险清单与 SPOF/瓶颈诊断；也可将任意 Markdown 大纲渲染为思维导图。面向需要理解与维护代码库的开发者及 AI coding agent，MCP 暴露 7 个工具并带 16,000 字符 token 上限护栏，支持 install-skill 安装到 agent 技能目录。Python 3.9+ 即可运行，无其他依赖。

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

- 一条命令生成自包含离线 HTML（思维导图/架构图/流程图三合一）
- MCP 服务器暴露 7 个结构化 JSON 工具，附带 token 护栏
- mindmap audit 提供 SPOF、瓶颈、盲点等结构性诊断
- install-skill 可将 agent 技能装到 claude/cursor/antigravity 等目录

## 适用场景

- 离线浏览和搜索大型代码库的结构与依赖
- 改代码前用 callers/tests_for/trace 评估影响范围
- 为 IDE 里的 AI agent 提供代码库上下文与审计工具
- 把研究笔记或方案大纲渲染成思维导图

## 场景标签

 · 领域:开发者工具/代码可视化

## 证据(README 行号)

> L5: **One command. Self-contained HTML. No server, no cloud, no dependencies.**
> L69: ## Use it from an IDE / AI coding agent
> L88: * **MCP server** (any MCP-capable IDE/agent): `python -m mindmap_design.mcp_server` (or `uvx --from mindmap-design 

## 星数曲线

```mermaid
xychart-beta
    title "radpy-v4/mindmap-design 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 25
    line [15, 17, 18, 24]
```

2026-12-21 15 → 2026-12-25 24（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2a2234e4f6a8` · [字段定义](../../DATASET.md)*
