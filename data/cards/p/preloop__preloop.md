# preloop/preloop

⭐ 106 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**AI agent 控制平面：治理 agent 的工具调用、模型调用与预算**

位于 AI agent 与其工具、模型之间的治理服务：提供 MCP 防火墙（YAML+CEL 规则的允许/拒绝/挂起审批）、兼容 OpenAI/Anthropic/Gemini 的模型网关（token 计量与预算）、会话时间线、人工审批通道（手机/Slack/邮件等）以及由 issue、PR、webhook、定时或 CI 触发并运行 agent 的 Flows。无需 SDK 或改动 agent 代码，面向使用 Claude Code、Codex CLI、Cursor 等 MCP 客户端并需要对 agent 行为、成本和审批做集中管控的团队。Apache 2.0，可用 Docker Compose 或 Helm 自托管，也可使用 Preloop Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 防火墙：按工具/参数设置 allow、deny、hold 审批规则
- OpenAI/Anthropic/Gemini 兼容网关，按 agent、session、API key、flow 归因成本并设预算
- 审批请求送达手机、手表、Slack、Teams、邮件、webhook 或 CLI
- 25 个 flow 预设：PR 审查、issue 实现、CI 修复、SBOM 校验等

## 适用场景

- 团队统一查看并管控各 agent 的工具调用与模型花费
- 对高风险命令（如部署）设置人工审批
- 让 agent 自动处理 issue 和 PR 并接受治理规则
- 自托管满足数据不出机的合规需求

## 场景标签

`模型网关` `LLM 可观测性` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14: Preloop sits between your AI agents and the tools and models they use. You see what each agent does and what it cos
> L149: |**MCP firewall**|Allow, deny, hold for approval or require a justification on any tool call. Ordered rules in YAM
> L150: |**AI model gateway**|OpenAI-, Anthropic- and Gemini-compatible endpoints. Allowed-model lists, token accounting, 

## 星数曲线

```mermaid
xychart-beta
    title "preloop/preloop 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 96 --> 109
    line [97, 98, 97, 108, 105, 104, 102, 103, 104, 105, 106, 106]
```

2026-12-02 97 → 2026-12-31 106（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `9cae71a2c5c0` · [字段定义](../../DATASET.md)*
