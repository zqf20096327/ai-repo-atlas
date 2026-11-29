# preloop/preloop

⭐ 97 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**AI agent 控制平面：治理工具与模型调用、运行代理流程**

自托管的 AI agent 治理服务，位于 agent 与其可达资源之间：MCP 防火墙对工具调用做允许/拒绝/人工审批，模型网关按模型、agent、会话、API key 维度记账并设预算，策略以 YAML+CEL 表达，每次会话有统一时间线。软件工厂部分在 GitHub/GitLab/Jira 等事件触发时于托管容器或自有 runner 中运行 agent，产出可审查的 PR。CLI 为客户端，支持 Docker Compose 与 Helm 自托管或接入 Preloop Cloud；OSS 版无用户间角色与访问控制，该能力在 Cloud/Enterprise 版。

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

- MCP 防火墙：允许、拒绝或挂起任意工具调用等待人工审批（YAML + CEL 策略）
- 模型网关：OpenAI/Anthropic/Gemini 兼容，含预算、token 记账与归因
- 事件驱动的 Flows 在托管容器或私有 runner 中运行 agent，产出可审查 PR
- 会话时间线观测与证据包输出（CRA/AI Act 风格）

## 适用场景

- 平台与安全团队在 agent 接入生产系统前做治理
- 工程团队追踪编码 agent 的成本并保留审计轨迹
- 把工单和事件转化为有边界、可审查的 agent 任务
- 从控制台、手机或手表干预运行中的 agent

## 场景标签

`模型网关` `LLM 可观测性` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent control plane and software factory.**
> L17: - **Control plane.** An MCP firewall that allows, denies or holds any tool call for human approval; an AI model gat
> L64: |**AI Model Gateway**|OpenAI-, Anthropic- and Gemini-compatible. Budgets, allowed-model lists, token accounting, at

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `d25ea458cbe4` · [字段定义](../../DATASET.md)*
