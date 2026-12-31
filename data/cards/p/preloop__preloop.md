# preloop/preloop

⭐ 106 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**AI 代理的控制平面：治理代理的工具与模型调用**

介于 AI 代理与其工具、模型之间的控制平面：以 OpenAI/Anthropic/Gemini 兼容网关对模型调用做归因与预算控制，以 YAML+CEL 规则对工具调用允许、拒绝或挂起审批，审批可经手机、Slack、Teams 等渠道完成。提供会话时间线、成本核算、哈希链审计，以及由 issue/PR/webhook/CI 触发代理工作的流程（25 个预设）。无需 SDK、不改代理代码，兼容 Claude Code 等 MCP 客户端。Apache 2.0，可 Docker Compose/Helm 自托管。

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

- 兼容 OpenAI/Anthropic/Gemini 端点的模型网关，按代理/会话/API key/流程归因并设软硬预算
- YAML+CEL 规则对任意工具调用允许、拒绝或挂起审批，覆盖 MCP 与内置工具
- 审批请求可达手机、手表、Slack、Teams、邮件、webhook 或 CLI，超时默认拒绝
- 流程在自有 runner 或容器中启动代理，每步受同一防火墙、审批与预算约束

## 适用场景

- 统一查看团队所有代理的调用、成本与预算
- 对高风险命令设置人工审批流程
- 用流程自动处理 issue 实现、PR 审查与 CI 修复

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The open-source AI agent control plane and software factory.**
> L14: Preloop sits between your AI agents and the tools and models they use. You see what each agent does and what it cos
> L38: No SDK and no changes to agent code. Works with Claude Code, Codex CLI, OpenCode, Cursor, Gemini CLI, Copilot CLI, 

## 星数曲线

```mermaid
xychart-beta
    title "preloop/preloop 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 96 --> 109
    line [97, 98, 97, 108, 105, 104, 102, 103, 104, 105, 106, 106]
```

2026-12-02 97 → 2026-12-31 106（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `1cdc20c1c5dd` · [字段定义](../../DATASET.md)*
