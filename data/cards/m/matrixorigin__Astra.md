# matrixorigin/Astra

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/matrixorigin/Astra) · 组织维护

**企业级 agent 自托管运行时：上下文编排、执行审计与恢复**

Astra 是一个自托管的 agent 运行时，面向长期运行的 agent 任务：每次模型请求由带预算的上下文组装管线（ContextPipe，五阶段 Plan/Bind/Optimize/Execute/Feedback）完成，可用 EXPLAIN ANALYZE 查看上下文来源与耗时；每次尝试、配置变更与检查点均版本化，可 diff、回放与恢复。Server 负责准入与策略，User Runner 在用户自己的环境内执行工具调用。以单二进制发布（CLI/TUI/Server），另有 Web 控制台与 TypeScript SDK。1.0 前公共接口可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ContextPipe 上下文组装管线，附 EXPLAIN ANALYZE 溯源视图（论文称 token 减少 31%）
- 尝试/检查点版本化，支持 diff、事件回放与带约束恢复
- Server 准入 + User Runner 在私有环境内执行，凭据与代码不出本地
- Jev 判断层可选，普通 LLM 可经共享契约承担同一判断角色

## 适用场景

- 把 agent 变成跨用户、应用与审批边界的共享基础设施
- 需要在私有仓库与内网环境中执行 agent 工具调用
- 审计每次模型请求收到了什么上下文、执行了什么动作
- 长时任务在断连、重试后恢复并保留证据

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: Astra is a self-hosted runtime for long-running agent Work. Every model
> L125: |**Control**|What is this identity allowed to do?|Policy and provider admission: permission, side effects, routing
> L126: |**Execution**|Where should the action happen?|Server providers, User Runners deployed through CLI or Edge, MCP, a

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4cb653895cef` · [字段定义](../../DATASET.md)*
