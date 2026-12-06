# preloop/preloop

⭐ 98 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**自托管 AI agent 控制平面：治理每个工具与模型调用**

Preloop 是一个可自托管的单一服务，位于 AI agent 与其访问的各类资源之间，对每次工具调用和模型调用做治理、归因与记录，并可在工作到达时替用户运行 agent。包含两半：控制平面（MCP 防火墙、带预算与归因的模型网关、YAML+CEL 策略即代码、会话时间线）与软件工厂（由 GitHub/GitLab/Jira/webhook/CI 触发的 flow，在托管容器或自有 runner 中运行 agent，产出可审查的 pull request）。面向平台/安全团队与运行编码 agent 的工程团队，提供 CLI、云版与 Docker Compose 自托管路径；OSS 版无用户间角色与访问控制。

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

- MCP 防火墙：允许/拒绝/挂起任意工具调用，支持人工审批
- AI 模型网关：预算、模型白名单、token 计量与归因，兼容 OpenAI/Anthropic/Gemini 协议
- 25 个 flow 预设：PR 审查、issue 实现、工单分诊、漏洞扫描、证据包等
- 人工审批渠道覆盖手机、手表、Slack、Mattermost、Teams、邮件、webhook

## 适用场景

- 编码 agent 进入生产环境前按策略治理工具与模型调用
- 按模型/agent/会话/API key 追踪与预算化 LLM 支出
- 把工单与 CI 事件转为有人工审批的受限 agent 任务
- 为 CRA / EU AI Act 类审查收集运行证据包

## 场景标签

`模型网关` `LLM 可观测性` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent control plane and software factory.**
> L17: - **Control plane.** An MCP firewall that allows, denies or holds any tool call for human approval; an AI model gat
> L133: - **Model providers:** OpenAI, Anthropic, Google, Amazon Bedrock, Azure OpenAI, Alibaba Cloud Model Studio, DeepSe

## 星数曲线

```mermaid
xychart-beta
    title "preloop/preloop 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-06"]
    y-axis "stars" 78 --> 99
    line [79, 89, 91, 92, 96, 95, 96, 97, 98, 98]
```

2026-11-06 79 → 2026-12-06 98（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `abc8d09d97db` · [字段定义](../../DATASET.md)*
