# systempromptio/systemprompt-core

⭐ 12 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/systempromptio/systemprompt-core) · [官网](https://systemprompt.io) · 组织维护

**给企业 Agent 系统提供身份、网关与审计控制面的 Rust 库**

以 Rust 库形式发布的 Agent 治理控制面：提供 OAuth2/OIDC 身份、Anthropic 兼容的模型网关、MCP 工具的受管执行、A2A 传输、范围检查与限流、以及把身份/决策/结果/推理用量关联的审计记录，状态存于 PostgreSQL。行为通过编译期扩展契约注册，用 YAML 配置部署。核心库为 BSL-1.1 源码可得许可，生产使用需商业许可；另提供 MIT 许可的评估模板与基准。主体面向需要自托管治理运行时的企业开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OAuth2/OIDC 身份绑定与基于 PostgreSQL 的决策/用量审计记录
- Anthropic 兼容 /v1/messages 模型网关与可配置上游路由
- 受管 MCP 工具执行与 A2A 传输，含范围检查、凭证模式检测与限流
- 编译期（inventory）扩展契约，贡献路由、providers、任务与迁移

## 适用场景

- 给公司内部 Agent 平台加统一的身份、权限与审计层
- 自托管模型网关并保留完整推理用量审计数据
- 通过扩展契约把企业自有工具和业务能力纳入治理范围

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: SystemPrompt Core is the Rust library for a control plane you operate: identity, model access, MCP tool execution, p
> L15: Connect supported AI clients to your gateway and expose governed MCP tools. Core binds requests to identity, evalua
> L21: |MCP and agents|Governed tool access and hosted agents with A2A transport.|

## 星数曲线

```mermaid
xychart-beta
    title "systempromptio/systemprompt-core 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-17", "2026-12-20", "2026-12-29"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-11-30 10 → 2026-12-29 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5720eee525f9` · [字段定义](../../DATASET.md)*
