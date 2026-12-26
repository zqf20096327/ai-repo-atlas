# preloop/preloop

⭐ 104 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**AI agent 治理控制平面：审计、限预算、审批工具与模型调用**

部署在 AI agent 与其工具/模型之间的控制平面服务：将 agent 调用路由经 MCP 防火墙与模型网关，提供按会话的工具调用时间线、按 agent/key/流程的 token 与花费归因、软/硬预算限制、YAML+CEL 策略规则，以及经手机/Slack/邮件等渠道的人工审批。还提供 Flows：在 issue/PR/webhook/CI 事件触发时运行 agent 并产出 PR。Apache 2.0，支持 Docker Compose/Helm 自托管或使用 Preloop Cloud；无需 SDK，不改 agent 代码。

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

- MCP 防火墙：按 YAML+CEL 规则允许/拒绝/挂起任意工具调用并转入人工审批
- 兼容 OpenAI/Anthropic/Gemini 端点的模型网关，提供 token 记账与预算控制
- 审批请求可路由到手机、手表、Slack、Teams、邮件、webhook 或 CLI
- 仓库内置 25 个 Flows 预设（PR 评审、issue 实现、CI 修复等）

## 适用场景

- 统一查看和治理团队所有 AI agent 的调用与花费并设月度预算
- 对部署等高风险命令设置人工审批关卡
- 让 agent 在 issue/PR 事件触发下按同一套策略自动干活并交 PR 评审

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The open-source AI agent control plane and software factory.**
> L14: Preloop sits between your AI agents and the tools and models they use. You see what each agent does and what it cos

## 星数曲线

```mermaid
xychart-beta
    title "preloop/preloop 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-26"]
    y-axis "stars" 96 --> 109
    line [97, 98, 97, 108, 105, 104, 102, 103, 104, 104]
```

2026-11-27 97 → 2026-12-26 104（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e83d265f2734` · [字段定义](../../DATASET.md)*
