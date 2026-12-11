# ccarter01011/traxagent-claude-plugin

⭐ 248 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/ccarter01011/traxagent-claude-plugin) · [官网](https://www.traxagent.io) · 组织维护

**让 AI 助手回答团队 AI 开销与省钱建议的只读 MCP 服务器**

TraxAgent 聚合 Anthropic、OpenAI、Gemini API 及 Claude Code、Codex、Cursor 等多种 AI 工具的用量与成本数据，按团队和个人汇总，提供排名的省钱建议（含月度金额与具体改动步骤）、按任务类型对比模型成功率与单位成本、AI 资产登记、支出上限预警等功能。本仓库是其 Claude Code 插件，内含本地 /spend-audit 命令、演示与正式两个 MCP 服务器及两个 skill；同一只读 MCP 端点也可接入 Claude、ChatGPT、Cursor、VS Code 等 MCP 客户端。MCP 服务器在 TraxAgent 付费计划上提供，月度 AI 开销 $100 以内免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读 MCP 服务器聚合多供应商 AI 用量与成本数据
- 按工作量排序的省钱建议清单，含月度金额与具体改动
- 按任务类型对比各模型成功率与每次成功成本
- /spend-audit 命令本地读取 Claude Code 日志，无需账号

## 适用场景

- 预算会议前汇总各团队 AI 开销与可削减项
- 审计无主或 30 天未用的 API key
- 给工程师设置日/周/月 AI 支出上限并提前预警

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L13: TraxAgent pulls them into one place every night, by team and by person. Then an AI review goes through your usage a
> L15: This repo is the Claude Code plugin. The same read-only server, `https://www.traxagent.io/mcp`, also works in Claud

## 星数曲线

```mermaid
xychart-beta
    title "ccarter01011/traxagent-claude-plugin 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-11"]
    y-axis "stars" 57 --> 269
    line [74, 137, 136, 173, 171, 170, 252, 250, 249, 248, 248]
```

2026-11-21 74 → 2026-12-11 248（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a666a14fa8e6` · [字段定义](../../DATASET.md)*
