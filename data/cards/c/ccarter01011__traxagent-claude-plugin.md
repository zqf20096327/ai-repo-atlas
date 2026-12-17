# ccarter01011/traxagent-claude-plugin

⭐ 247 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ccarter01011/traxagent-claude-plugin) · [官网](https://www.traxagent.io) · 个人维护

**面向团队的 AI 支出审计：MCP 服务器+Claude Code 插件**

TraxAgent 的只读 MCP 服务器与 Claude Code 插件：每晚汇总 Anthropic、OpenAI、Gemini API 及 Claude Code/Codex/Cursor 等工具的用量，按团队与个人归集成本，由 AI 审查生成按实施难度排序的节省建议清单，并支持在仓库中直接落地修改开 PR。插件含本地日志审计命令、demo 服务器与两个 skill；服务器端提供仪表盘、预算上限与 AI registry。MCP 服务器需 TraxAgent 账号，免费额度覆盖每月 $100 支出。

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

- 只读 MCP 服务器，OAuth 2.1 (PKCE) 登录，支持 Claude/ChatGPT/Cursor/VS Code 等 MCP 客户端
- /spend-audit 从本地 Claude Code 日志生成分模型/项目/日的成本报告，数据不出本机
- 按任务类型比较各模型成功率与单次成功成本
- 清单化 AI registry：API key、编码 agent、席位与归属审计

## 适用场景

- 预算会议前查明各团队上月的 AI 花费与可削减项
- 清理 30 天未使用的 API key、识别无主的 AI 工具
- 为工程师设置日/周/月支出上限并提前告警

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L13: TraxAgent pulls them into one place every night, by team and by person. Then an AI review goes through your usage a
> L15: This repo is the Claude Code plugin. The same read-only server, `https://www.traxagent.io/mcp`, also works in Claud
> L158: |`ai-spend` MCP server|Read-only tools: `get_spend_summary`, `get_spend`, `get_people_spend`, `list_fixes`, `get_f

## 星数曲线

```mermaid
xychart-beta
    title "ccarter01011/traxagent-claude-plugin 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-17"]
    y-axis "stars" 57 --> 269
    line [74, 137, 136, 173, 171, 170, 252, 250, 249, 248, 248]
```

2026-11-21 74 → 2026-12-17 248（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1afccbc352af` · [字段定义](../../DATASET.md)*
