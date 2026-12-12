# Djarvur/go-ultimate

⭐ 33 · Go · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Djarvur/go-ultimate) · [官网](https://github.com/Djarvur/cc-mplace) · 个人维护

**面向 AI 编码代理的 Go 开发技能包（SKILL.md 格式）**

将多个 Go 技能、Google/Uber 风格指南与 agent/MCP 实践文档合成为一个 SKILL.md 格式的技能，供 Claude Code、Codex、Cursor、Copilot CLI、OpenCode 等 harness 使用。触发后检测项目 Go 版本、按决策树路由项目类型（CLI/库/服务/MCP server/AI agent），加载对应 references 深度文档并给出代码审查清单；通过显式优先级梯子解决规则冲突。v0.15.0，MIT 许可，各 harness 提供插件清单或手动安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md + 按需加载的 references 渐进式披露结构
- 项目类型决策树路由与九条不可协商原则
- 每个受支持 harness 提供插件清单安装路径
- 带上游漂移检查脚本（check-source-versions.sh）

## 适用场景

- 让 AI 编码代理按统一架构规范编写 Go 项目
- 生成 MCP server 或 AI agent 的 Go 项目脚手架
- 对 Go 代码做结构化审查与生产就绪检查

## 场景标签

`代码生成` `代码审查` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A single, opinionated AI agent skill for writing the best Go programs — synthesized from four general-Go skills, fou
> L5: > **Status:** v0.15.0. Designed for Claude Code, Codex, Cursor, Grok Build, GitHub Copilot CLI, OpenCode, Hermes Age
> L23: go-ultimate ships a plugin manifest per harness (see the repo root), so the same skill installs natively on each. I

## 星数曲线

```mermaid
xychart-beta
    title "Djarvur/go-ultimate 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-27", "2026-12-03", "2026-12-12"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-13 31 → 2026-12-12 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `99f613488945` · [字段定义](../../DATASET.md)*
