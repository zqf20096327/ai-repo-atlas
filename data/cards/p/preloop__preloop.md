# preloop/preloop

⭐ 97 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**自托管 AI agent 治理控制平面：管控工具与模型调用**

一个可自托管的服务，置于 AI agent 与其访问的资源之间：MCP 防火墙按 YAML+CEL 策略允许、拒绝或暂扣工具调用；模型网关提供预算与按模型/agent/会话/API key 的用量归因；每个会话生成统一运行时间线。软件工厂部分在 GitHub/GitLab/Jira 等事件触发时于容器或私有 runner 运行 agent，附带 21 个预设流程（PR 审查、工单分诊、CI 修复等），支持从控制台、手机、手表介入运行中的 agent。开源版无用户间角色与访问控制，该能力在企业版/云版。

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

- MCP 防火墙：允许/拒绝/要求人工审批每个工具调用（YAML + CEL 策略）
- AI 模型网关：预算、允许模型清单、token 计量与用量归因
- 软件工厂：事件触发的 agent 流程，21 个预设，产出可审查的 pull request
- 人工审批渠道覆盖移动端、手表、Slack、Teams、邮件、webhook

## 适用场景

- 平台/安全团队在生产系统接入前治理 agent 的工具调用
- 工程团队追踪编码 agent 的成本并保留审计轨迹
- 把工单和事件转化为有边界、可审查的 agent 任务
- 为 CRA/AI Act 类审查收集证据包

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent control plane and software factory.**
> L17: - **Control plane.** An MCP firewall that allows, denies or holds any tool call for human approval; an AI model gat

## 星数曲线

```mermaid
xychart-beta
    title "preloop/preloop 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 78 --> 98
    line [80, 81, 82, 79, 89, 91, 92, 96, 95, 96, 97, 97]
```

2026-10-27 80 → 2026-11-29 97（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5e69e34b3c2c` · [字段定义](../../DATASET.md)*
