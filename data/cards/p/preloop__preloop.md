# preloop/preloop

⭐ 103 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**给 AI Agent 团队提供工具/模型调用治理的统一控制平面**

部署在 AI Agent 与其调用的工具、模型之间的控制平面服务：以 MCP 防火墙对工具调用做允许/拒绝/挂起审批，以兼容 OpenAI/Anthropic/Gemini 的模型网关做用量归属与预算控制，并记录会话时间线与哈希链审计日志。附带「软件工厂」部分，通过 flow 在 issue、PR、webhook、定时或 CI 事件触发时运行 Agent，产出可审查的 pull request。无需 SDK，兼容 Claude Code 等多个 Agent 与任意 MCP 客户端。Apache 2.0，另有 Cloud 与商业 Enterprise 版本。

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

- MCP 防火墙：YAML + CEL 规则对工具调用允许/拒绝/挂起审批
- 兼容 OpenAI/Anthropic/Gemini 的模型网关，按 agent/session/key/flow 归属成本并设预算
- 审批请求可通过手机、Slack、Teams、邮件、webhook 或 CLI 送达
- 25 个内置 flow 预设（PR 审查、issue 实现、CI 修复等）

## 适用场景

- 为团队内的 AI Agent 设置工具白名单与风险命令审批
- 统计并限制各 Agent 的 token 花费与月度预算
- 让 Agent 自动处理 issue 与 PR 审查，人工最终把关
- 自托管部署以满足数据不出网与审计留痕要求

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
    x-axis ["2026-11-20", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 94 --> 109
    line [95, 96, 97, 98, 97, 108, 105, 104, 102, 103, 103]
```

2026-11-20 95 → 2026-12-19 103（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `7ac6d9b085a2` · [字段定义](../../DATASET.md)*
