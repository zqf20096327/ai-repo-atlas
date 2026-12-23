# preloop/preloop

⭐ 104 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**AI agent 治理控制平面：统一管控工具与模型调用**

位于 AI agent 与其工具、模型之间的控制平面：提供 MCP 防火墙（YAML+CEL 规则对工具调用允许/拒绝/暂扣待审批）、OpenAI/Anthropic/Gemini 兼容的模型网关与用量归因、成本预算、人工审批通道（手机/Slack/Teams/webhook/CLI）、会话时间线与哈希链审计。Flows 可在 issue、PR、webhook、定时或 CI 事件触发时启动 agent 并产出待审 PR。无需 SDK、不改 agent 代码，兼容 Claude Code、Cursor 等任意 MCP 客户端。Apache 2.0，另有商业版 Enterprise。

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

- MCP 防火墙：按工具与参数的 allow/deny/hold 规则（YAML+CEL）
- OpenAI/Anthropic/Gemini 兼容模型网关，按 agent/session/key/flow 归因计费
- 人工审批覆盖手机、手表、Slack、Teams、邮件、webhook、CLI
- Flows 以 25 个预设把 agent 接入 issue/PR/CI 触发的工作流

## 适用场景

- 为团队所有 agent 的工具与模型调用设置统一策略和预算
- 高风险命令（如生产部署）暂扣等待人工审批
- 自动触发 agent 处理 issue 或审查每个 pull request
- 自托管部署以满足数据不出网的合规要求

## 场景标签

`模型网关` `工作流自动化` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The open-source AI agent control plane and software factory.**
> L14: Preloop sits between your AI agents and the tools and models they use. You see what each agent does and what it cos
> L29: - **Know what they cost, and cap it.** An OpenAI-, Anthropic- and Gemini-compatible gateway attributes every model 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `7e6dffbe5576` · [字段定义](../../DATASET.md)*
