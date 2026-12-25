# matrixorigin/Astra

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/matrixorigin/Astra) · 组织维护

**面向企业 agent 的自托管上下文到执行运行时**

Astra 是一个自托管的 agent 运行时，提供持久化 Work、上下文管线（ContextPipe）、策略与提供方准入、以及 Runner 执行边界：每次模型请求经预算化管线组装，每次尝试留下可检查、diff、回滚的证据，并通过 EXPLAIN ANALYZE 展示上下文来源与计时。以单一二进制分发 CLI/TUI/Server，附 Web 仪表盘与 TypeScript SDK，BYOK 接入任意模型端点；可选集成 Jev 判断模型，普通 LLM 亦可经同一契约承担判断角色。发布安装脚本支持 Linux 与 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Context Pipeline 五阶段上下文组装，附 EXPLAIN ANALYZE 证据追踪
- Server 准入 + User Runner 在私有环境内执行工具调用
- 可选 Jev 判断层：记忆过滤、课程判定、请求分类、技能选择
- 单二进制分发（CLI/TUI/Server）加 Web 仪表盘与 TypeScript SDK

## 适用场景

- 让长时任务 agent 在私有仓库与内网环境中受治理地执行操作
- 多用户/多应用共享的 agent 基础设施需要审计与回滚证据
- 为长程任务做预算化的上下文组装以降低 token 消耗

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: Astra is a self-hosted runtime for long-running agent Work. Every model
> L96: Use Astra when an agent becomes shared infrastructure across users,
> L132: |**Execution**|Where should the action happen?|Server providers, User Runners deployed through CLI or Edge, MCP, a

## 星数曲线

```mermaid
xychart-beta
    title "matrixorigin/Astra 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-05", "2026-12-24", "2026-12-25"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-11-26 36 → 2026-12-25 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a4a8245f0208` · [字段定义](../../DATASET.md)*
