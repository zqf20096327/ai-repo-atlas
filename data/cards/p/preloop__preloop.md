# preloop/preloop

⭐ 104 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**AI agent 治理控制面：管控工具与模型调用、审批与预算**

位于 AI agent 与其工具/模型之间的治理层：提供 MCP 防火墙（YAML+CEL 规则允许/拒绝/挂起工具调用）、兼容 OpenAI/Anthropic/Gemini 的模型网关与预算归因、会话时间线、多渠道人工审批（手机/Slack/Teams/webhook 等），并可在 issue/PR/webhook/定时事件触发时按同一规则代运行 agent（flows，含 25 个预设）。无 SDK、不改 agent 代码，通过 /mcp 接入。Apache 2.0，可 Docker Compose/Helm 自托管，另有 Cloud 与商业 Enterprise 版。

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

- MCP 防火墙：YAML+CEL 规则按参数对任意工具调用 allow/deny/hold
- OpenAI/Anthropic/Gemini 兼容网关，按 agent/会话/key 归因 token 与花费
- 人工审批触达手机、手表、Slack、Teams、邮件、webhook 或 CLI
- flows 从 issue/PR/webhook/CI 触发 agent，输出可审查的 pull request

## 适用场景

- 为团队的 Claude Code/Cursor 等 agent 统一设置工具白名单与审批
- 按 agent/会话追踪并封顶模型调用花费
- 生产部署类危险命令先经人工审批再放行
- 用预设 flow 自动审查每个 pull request

## 场景标签

`模型网关` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The open-source AI agent control plane and software factory.**
> L14: Preloop sits between your AI agents and the tools and models they use. You see what each agent does and what it cos
> L117: |**MCP firewall**|Allow, deny, hold for approval or require a justification on any tool call. Ordered rules in YAM

## 星数曲线

```mermaid
xychart-beta
    title "preloop/preloop 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 94 --> 109
    line [95, 96, 97, 98, 97, 108, 105, 104, 102, 103, 104, 104]
```

2026-11-24 95 → 2026-12-23 104（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `f087639b2937` · [字段定义](../../DATASET.md)*
