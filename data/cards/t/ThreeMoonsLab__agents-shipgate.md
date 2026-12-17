# ThreeMoonsLab/agents-shipgate

⭐ 80 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/ThreeMoonsLab/agents-shipgate) · [官网](https://threemoonslab.com/agents-shipgate/) · 组织维护

**AI 生成 agent 能力变更的确定性合并门禁 CLI 与 GitHub Action**

本地优先、静态的 Tool-Use Readiness 审查工具：扫描 MCP、OpenAPI、OpenAI Agents SDK、Anthropic Messages API、Google ADK、LangChain/LangGraph、CrewAI、n8n 等工具面产物，对 PR 中的工具授权、权限规则、MCP 服务器配置变更生成确定性差异报告与合并裁决（blocked/需人工）。默认不执行 agent、不调用 LLM、不访问网络；绑定清单（shipgate.yaml#agent_bindings）支撑 blocker 命名，缺失时返回 insufficient_evidence 并转人工。以 CLI（pipx/uvx）与 GitHub Action 形式分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 静态扫描 MCP/OpenAPI/多框架工具面，无 LLM 调用与网络访问，输出确定性报告
- suppression-immune 的门禁移除检测（agent 删除 CI 门禁的变更会被拦截）
- 单一决策引擎生成 verdict，PR 评论、Check Runs、Action 输出为其确定性投影
- 静态证据无法覆盖动态构建的工具面时返回 insufficient_evidence 并转人工

## 适用场景

- 在 PR 合并前审查编码 agent 对 .mcp.json/.claude/settings.json 等权限配置的改动
- 给仓库加 GitHub Action，在每次 PR 上自动评论工具能力差异
- 拦截 agent 添加带过宽权限范围（如 stripe:*）的工具
- 自托管仓库审计 host 配置快照与基线

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: Agents Shipgate is an open-source CLI and GitHub Action for local-first, static
> L21: deterministic **Tool-Use Readiness Report** before your agent gets
> L130: framework tool definitions — the same engine gates that too, with a manifest.

## 星数曲线

```mermaid
xychart-beta
    title "ThreeMoonsLab/agents-shipgate 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-12-16", "2026-12-17"]
    y-axis "stars" 79 --> 88
    line [87, 80, 80]
```

2026-11-18 87 → 2026-12-17 80（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `37cd4cead459` · [字段定义](../../DATASET.md)*
