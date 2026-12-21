# Jack-mi/codexwright

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Jack-mi/codexwright) · [官网](https://jack-mi.github.io/codexwright/) · 个人维护

**为 Codex SDK 构建与验证 agentic 工作流的构建期服务**

codexwright 是面向 Codex SDK 的构建期架构与构造服务，由 Agent Skills 与本地 stdio MCP 服务器组成，覆盖 build、migrate、evaluate、verify 生命周期。它不替代 Codex SDK 运行时：生成物是独立的 Codex SDK 包（含库、mas CLI 与任务级 MCP 入口），运行时不导入 codexwright。每次目标写入需逐页人工 diff 审批，提供 mas eval/compare/analyze、OTLP trace、cost 及 Docker+CI 脚手架。可通过 Codex、Claude Code、OpenCode 等宿主使用。PyPI 与 marketplace 包尚未发布，仅可源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- build→migrate→evaluate→verify 生命周期 Skills 与本地 stdio MCP 服务器
- 每次写入强制逐页人工 diff 审批（apply 需显式暴露 CODEXWRIGHT_ALLOW_APPLY=1）
- 生成独立 Codex SDK 包，含 Dockerfile、healthcheck 与 CI 工作流脚手架
- 内置 eval、compare、analyze、OTLP trace 与 cost 命令

## 适用场景

- 把手写或 LangGraph/CrewAI 编写的 agent 工作流迁移到 Codex SDK
- 在发布前对 agent 工作流做确定性评估与差异核验
- 在 Codex/Claude Code/OpenCode 中以 MCP 工具形式管理工作流构建

## 场景标签

`Agent 框架` `工作流自动化` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: Agent Skills + a human-approved MCP server. Make AI coding deterministic and repeatable.
> L117: No. `codexwright` is a build-time architecture and construction service (Skills + local stdio MCP). Generated work
> L123: No. Host adapters in Codex, Claude Code, OpenCode, or any stdio MCP client only load the Skills and invoke the `co

## 星数曲线

```mermaid
xychart-beta
    title "Jack-mi/codexwright 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-21"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-13 5 → 2026-12-21 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `07c04327091d` · [字段定义](../../DATASET.md)*
