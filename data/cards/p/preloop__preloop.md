# preloop/preloop

⭐ 103 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**AI agent 治理控制面：统一管控工具与模型调用**

位于 AI agent 与其工具、模型之间的控制面服务：提供 MCP 防火墙（YAML+CEL 规则的允许/拒绝/挂起审批）、兼容 OpenAI/Anthropic/Gemini 的模型网关（含 token 计量与归属）、预算控制、人类审批通道（手机/Slack/邮件等）、会话时间线与哈希链审计日志。另含"软件工厂"：由 issue、PR、webhook、定时或 CI 事件触发的 flow 驱动 agent 工作，仓库内置 25 个预设。无 SDK、不改 agent 代码，支持 Docker Compose/Helm 自托管及云版本。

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

- MCP 防火墙：按 YAML+CEL 规则对工具调用允许/拒绝/挂起审批
- 兼容 OpenAI/Anthropic/Gemini 的网关，按 agent/会话/密钥归属并限额
- 审批请求可达手机、手表、Slack、Teams、邮件、webhook 或 CLI
- 由 issue/PR/webhook/定时/CI 触发的 agent flow，内置 25 个预设

## 适用场景

- 统一查看并管控团队所有 agent 的工具调用与模型开销
- 对生产部署等高危命令设置人工审批拦截
- 让 agent 自动处理 issue 和 PR 评审并保留审计记录
- 自托管替代托管 agent 平台以保持数据在内网

## 场景标签

`模型网关` `LLM 可观测性` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The open-source AI agent control plane and software factory.**
> L14: Preloop sits between your AI agents and the tools and models they use. You see what each agent does and what it cos
> L29: - **Know what they cost, and cap it.** An OpenAI-, Anthropic- and Gemini-compatible gateway attributes every model 

## 星数曲线

```mermaid
xychart-beta
    title "preloop/preloop 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 94 --> 109
    line [96, 95, 96, 97, 98, 97, 108, 105, 104, 102, 103, 103]
```

2026-11-19 96 → 2026-12-18 103（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `475c7b195af3` · [字段定义](../../DATASET.md)*
