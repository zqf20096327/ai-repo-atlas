# preloop/preloop

⭐ 106 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**AI agent 控制平面：治理 agent 的工具与模型调用**

位于 AI agent 与其工具、模型之间的治理层：记录每次工具调用、模型调用、策略决定、审批与花费，通过 YAML+CEL 规则允许、拒绝或挂起工具调用，挂起的调用路由到手机、Slack、邮件等渠道人工审批；提供与 OpenAI/Anthropic/Gemini 兼容的模型网关，按 agent/session/key 归属 token 与支出并设预算硬上限。Flows 可在 issue、PR、webhook、定时任务触发时运行 agent。Apache 2.0，可用 Docker Compose 或 Helm 自托管，无 SDK、无需修改 agent 代码。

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

- MCP 防火墙：按 YAML+CEL 规则对任意工具调用允许/拒绝/挂起审批
- 兼容 OpenAI/Anthropic/Gemini 的模型网关与预算、token 归因
- 审批请求可送达手机、手表、Slack、Teams、邮件、webhook、CLI
- Flows 从 issue/PR/webhook/CI 触发 agent，25 个内置预设

## 适用场景

- 为团队的 AI agent 设置工具白名单与危险命令审批流
- 按 agent/会话追踪并封顶模型调用支出
- 在 issue 或 PR 事件触发时让 agent 在受控规则下干活

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The open-source AI agent control plane and software factory.**
> L14: Preloop sits between your AI agents and the tools and models they use. You see what each agent does and what it cos
> L29: - **Know what they cost, and cap it.** An OpenAI-, Anthropic- and Gemini-compatible gateway attributes every model 

## 星数曲线

```mermaid
xychart-beta
    title "preloop/preloop 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 96 --> 109
    line [98, 97, 108, 105, 104, 102, 103, 104, 105, 106, 106]
```

2026-12-04 98 → 2027-01-02 106（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `20903024f229` · [字段定义](../../DATASET.md)*
