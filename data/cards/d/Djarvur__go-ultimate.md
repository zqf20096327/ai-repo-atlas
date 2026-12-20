# Djarvur/go-ultimate

⭐ 33 · Go · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Djarvur/go-ultimate) · [官网](https://github.com/Djarvur/cc-mplace) · 个人维护

**面向编程 agent 的 Go 开发技能包：给 Go 任务提供架构与规范指引**

将四个通用 Go 技能、四个 agent/MCP 来源、Google 与 Uber 风格指南及生产实践来源合成为一个 SKILL.md 格式的 agent 技能。按项目类型（CLI/库/后端服务/MCP server/AI agent）经决策树路由到对应架构、约定与评审清单，含九条核心原则与显式冲突优先级。提供按需加载的参考文档、项目模板、evals 及上游漂移检查脚本，通过各 harness 的插件市场或复制文件方式安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按项目类型决策树路由到对应架构与评审清单
- 九条非协商原则与显式优先级解决规则冲突
- 提供各 harness 的插件清单与市场安装路径
- source-versions.json 脚本检测上游来源漂移

## 适用场景

- 让 Claude Code 等 agent 按 Go 项目类型加载对应架构与规范
- 编写或评审 Go 代码时获取统一的规则与清单
- 为 MCP server 或 AI agent 类 Go 项目套用模板与 CI 工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A single, opinionated AI agent skill for writing the best Go programs — synthesized from four general-Go skills, fou
> L5: > **Status:** v0.15.0. Designed for Claude Code, Codex, Cursor, Grok Build, GitHub Copilot CLI, OpenCode, Hermes Age
> L13: |`skills/go-ultimate/SKILL.md`|The skill itself — when it applies, the non-negotiable principles, the project-type 

## 星数曲线

```mermaid
xychart-beta
    title "Djarvur/go-ultimate 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-12-03", "2026-12-20"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-21 31 → 2026-12-20 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f39046ca7f1c` · [字段定义](../../DATASET.md)*
