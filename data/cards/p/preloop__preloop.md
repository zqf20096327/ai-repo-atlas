# preloop/preloop

⭐ 98 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**给 AI agent 的自托管管控平面：治理工具与模型调用**

Preloop 是一个可自托管的服务，位于 AI agent 与其工具/模型之间：MCP 防火墙允许、拒绝或挂起工具调用以供人工审批；AI 模型网关按模型、agent、会话、API key 归集支出并施加预算；策略以 YAML + CEL 声明；每个会话有一条运行时时间线。另有软件工厂：GitHub/GitLab/Jira/CI 事件触发托管容器或自有 runner 上的 agent 运行，产出可评审的 PR。面向平台/安全团队与运行编码 agent 的工程团队，多用户协作，但 OSS 版没有用户间角色与访问控制（在 Cloud/Enterprise 版）。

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

- MCP 防火墙：对工具调用允许/拒绝/要求人工审批，YAML+CEL 策略
- AI 模型网关：OpenAI/Anthropic/Gemini 兼容，预算与按维度归因
- 事件驱动的 agent 流：21 个预设（PR 评审、issue 实现与分诊、CI 修复等）
- 移动端/手表/Slack 等渠道的人工审批与会话实时接管

## 适用场景

- 编码 agent 上生产前统一管控工具调用与成本
- 把工单和事件转成有预算边界、可评审的 agent 任务
- 为 CRA/AI Act 类合规评审收集证据包

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent control plane and software factory.**
> L17: - **Control plane.** An MCP firewall that allows, denies or holds any tool call for human approval; an AI model gat
> L28: MCP clients connect to `/mcp`. See the tested MCP protocol matrix for modern discovery, legacy initialization, and 

## 星数曲线

```mermaid
xychart-beta
    title "preloop/preloop 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05"]
    y-axis "stars" 78 --> 99
    line [82, 79, 89, 91, 92, 96, 95, 96, 97, 98, 98]
```

2026-11-02 82 → 2026-12-05 98（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `94c7814bc0fe` · [字段定义](../../DATASET.md)*
