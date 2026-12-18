# preloop/preloop

⭐ 103 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**给 AI agent 提供 MCP 防火墙、模型网关与审批的控制面**

部署在 agent 与其工具/模型调用之间的控制面服务：兼容 OpenAI/Anthropic/Gemini 端点的网关做 token 计量与归属，YAML+CEL 规则对任意工具调用执行允许/拒绝/挂起审批，审批可经手机、Slack、Teams、webhook、CLI 等渠道送达，超时默认拒绝；Flows 可在 issue、PR、webhook、定时或 CI 事件触发时启动 agent 并以 PR 形式交付。无需 SDK、不改动 agent 代码，支持 Claude Code、Codex CLI、Cursor 等 MCP 客户端；提供 Docker Compose/Helm 自托管与云版本，组织层功能（RBAC、SSO、多级审批）仅在 Cloud/Enterprise 版。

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

- OpenAI/Anthropic/Gemini 兼容网关，按 agent/会话/API key/flow 归属并设软硬预算
- YAML+CEL 策略对任意工具调用（含 MCP 与 Bash/Edit）允许、拒绝或挂起审批
- 一条命令发现本机已有 agent 并接入，无需 SDK 或改代码
- 25 个流程预设（PR 审查、issue 实现、CI 修复等）+ 哈希链审计日志

## 适用场景

- 为团队内多个 coding agent 统一设置工具权限与人工审批
- 按 agent/会话统计模型开销并设月度预算上限
- 在 issue 或 PR 事件触发时自动运行 agent 并产出可审查的 PR
- 自托管环境下留存哈希链审计记录以备合规检查

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The open-source AI agent control plane and software factory.**
> L28: - **Know what they cost, and cap it.** An OpenAI-, Anthropic- and Gemini-compatible gateway attributes every model 
> L133: ## Open-source alternative to AWS Bedrock AgentCore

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `05d438f39851` · [字段定义](../../DATASET.md)*
