# matrixorigin/Astra

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/matrixorigin/Astra) · 组织维护

**面向企业的自托管 agent 运行时：上下文组装、策略准入与执行证据**

Astra 是自托管的长时间运行 agent Work 运行时：每次模型请求由可 EXPLAIN 的预算化管道组装，每次尝试留下可检查、diff、回滚的证据，工具执行由 Runner 在用户自身环境中完成。提供 CLI、TUI、Server 单一二进制及 Web 面板与 TypeScript SDK；支持持久 Work（会话、检查点、恢复）、Context Pipeline 上下文组装、策略与 provider 准入。提供托管 Server 快速路径，BYOK 接入任意模型端点。1.0 前公共接口可能变更。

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

- Context Pipeline 五阶段上下文组装，附 EXPLAIN ANALYZE 追踪
- Server 准入 + User Runner 在私有环境执行的边界设计
- 每次尝试、配置变更与检查点均版本化，可 diff 与重放
- 可选 Jev 判断层接入四个决策点，普通 LLM 可通过共享契约替代

## 适用场景

- 将 agent 作为跨用户与信任边界的共享基础设施运营
- 在私有代码仓库与内网系统中执行工具调用而不暴露凭据
- 排查 agent 行为：查看模型收到的上下文与执行耗时
- 对长时间任务做检查点、恢复与跨会话交接

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: Astra is a self-hosted runtime for long-running agent Work. Every model
> L91: |**You are choosing**|A ready-to-use agent and embeddable harness|A composable agent harness|A shared, self-hosted 
> L93: |**Execution boundary**|The local or cloud environment selected for the task|Configured tools, sandboxes, storage, 

## 星数曲线

```mermaid
xychart-beta
    title "matrixorigin/Astra 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-27", "2026-12-05", "2026-12-07"]
    y-axis "stars" 34 --> 39
    line [35, 36, 37, 38, 38]
```

2026-11-07 35 → 2026-12-07 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `64d21e561053` · [字段定义](../../DATASET.md)*
