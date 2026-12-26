# anthropics/claude-code-base-action

⭐ 1,118 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/anthropics/claude-code-base-action) · 组织维护

**在 GitHub Actions 工作流中运行 Claude Code 的基础 Action**

anthropics/claude-code-action 中 base-action 目录的自动镜像仓库，本身不接受 PR 或 issue。作为 GitHub Action，它安装并运行 Claude Code，供用户在 CI 工作流中构建自定义流程：支持 prompt/prompt_file 输入、settings JSON 与 MCP 配置、JSON schema 结构化输出、session_id 续会话；认证支持 Anthropic API key、OAuth token、Workload Identity Federation 及 Bedrock/Vertex/Foundry 后端。文档强调它自身不做信任边界校验，处理不可信输入需改用 claude-code-action。MIT 许可。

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

- 在 GitHub Actions 中安装并运行 Claude Code，可构建任意自定义工作流
- 支持 MCP 配置、settings JSON、插件与插件市场安装
- 输出 structured_output、execution_file 与 session_id（--resume 续会话）
- 认证支持 API key、OAuth、OIDC Workload Identity Federation 及 Bedrock/Vertex/Foundry

## 适用场景

- 在 CI 工作流中运行自定义 Claude Code 自动化任务
- 对 PR 触发 Claude Code 代码审查流程
- 通过 --json-schema 获取结构化的类型化自动化输出

## 场景标签

`工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L13: This GitHub Action allows you to run Claude Code within your GitHub Actions workflows. You can use this to build an
> L19: This action is a thin wrapper that installs and runs Claude Code with the inputs you provide. It does **not** enfor

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/claude-code-base-action 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1060 --> 1123
    line [1065, 1067, 1070, 1072, 1074, 1075, 1077, 1079, 1082, 1086, 1089, 1090, 1092, 1095, 1096, 1097, 1099, 1103, 1105, 1106, 1105, 1109, 1110, 1112, 1118]
```

2026-11-27 1,065 → 2026-12-26 1,118（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d3dc8eaa1cd6` · [字段定义](../../DATASET.md)*
