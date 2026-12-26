# preloop/preloop

⭐ 104 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**AI agent 治理控制平面：统一管控工具与模型调用**

位于 AI agent 与其使用的工具、模型之间的治理层：提供 MCP 防火墙（YAML+CEL 规则的允许/拒绝/挂起审批）、OpenAI/Anthropic/Gemini 兼容的模型网关与成本核算、会话时间线、预算控制，以及由 issue/PR/CI 触发的 agent 流水线（Flows）与私有 runner。无需 SDK、不改 agent 代码，通过 MCP 端点接入 Claude Code、Codex CLI、Cursor 等客户端。Apache 2.0，支持 Docker Compose/Helm 自托管，另有商业 Cloud/Enterprise 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 防火墙：按工具调用粒度的允许/拒绝/挂起审批规则（YAML + CEL）
- OpenAI/Anthropic/Gemini 兼容网关，模型调用归属到 agent/会话/key 并计费
- 审批请求可路由到手机、手表、Slack、Teams、邮件、webhook 等渠道
- 25 个流水线预设，含 PR 审查、issue 实现、CI 修复等场景

## 适用场景

- 为团队内运行的多个 coding agent 统一设置工具权限与预算
- 高风险命令（如部署）挂起后由人工在 Slack/手机上审批
- 接 GitHub/GitLab/Jira 事件自动启动 agent 并产出待审 PR
- 自托管保留全部数据在网络内，生成审计与合规证据包

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The open-source AI agent control plane and software factory.**
> L14: Preloop sits between your AI agents and the tools and models they use. You see what each agent does and what it cos
> L120: |**AI model gateway**|OpenAI-, Anthropic- and Gemini-compatible endpoints. Allowed-model lists, token accounting, 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `ee03fba6472a` · [字段定义](../../DATASET.md)*
