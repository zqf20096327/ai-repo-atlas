# preloop/preloop

⭐ 98 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**AI Agent 控制平面：统一治理工具与模型调用、成本与审批**

作为位于 AI Agent 与其工具/模型调用之间的网关与治理层：发现机器上已有的 agent 并将其路由到 Preloop，每个会话生成包含工具调用、模型调用、策略决策、审批与花费的时间线；以 YAML+CEL 编写策略对工具调用做允许/拒绝/挂起审批，兼容 OpenAI/Anthropic/Gemini 端点的模型网关做 token 计量与预算控制；另提供由 issue/PR/webhook/定时触发 agent 的流程（flows）与 25 个预设。通过 curl 脚本安装 CLI，或用 Docker Compose/Helm 自托管。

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

- MCP 防火墙：YAML+CEL 规则对任意工具调用允许/拒绝/挂起审批
- 兼容 OpenAI/Anthropic/Gemini 的模型网关，按 agent/会话/API key/flow 归因与预算封顶
- 审批请求可达手机、手表、Slack、Teams、邮件、webhook 或 CLI
- 无 SDK、不改 agent 代码，兼容 Claude Code、Codex CLI 等 MCP 客户端

## 适用场景

- 为团队所有 AI agent 设置工具调用策略与风险审批
- 按 agent/会话/模型统计 token 与费用并设月度预算
- 让 agent 自动处理 issue 与 PR 审查并提交可审核的变更
- 生成带哈希链审计轨迹的证据包用于合规审查

## 场景标签

`模型网关` `LLM 可观测性` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L13: Preloop sits between your AI agents and the tools and models they use. You see what each agent does and what it cos
> L114: |**AI model gateway**|OpenAI-, Anthropic- and Gemini-compatible endpoints. Allowed-model lists, token accounting, 

## 星数曲线

```mermaid
xychart-beta
    title "preloop/preloop 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-07"]
    y-axis "stars" 78 --> 99
    line [79, 89, 91, 92, 96, 95, 96, 97, 98, 98]
```

2026-11-07 79 → 2026-12-07 98（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `bc84d947eebf` · [字段定义](../../DATASET.md)*
