# octog/octog

⭐ 14 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/octog/octog) · 组织维护 · 中文 README

**Rust 个人 Agent 运行时：管理执行生命周期、审批与崩溃恢复**

以 Rust 实现的 Personal Agent Runtime，定位为非模型 SDK、非 Coding Agent 包装器，把 Agent 执行的安全与恢复作为核心问题：提供 ACP 与 ModelProvider 双引擎、Chat/Task 双 Lane 调度、确定性资源锁、审批票据、副作用账本与 SQLite 持久化恢复。采用分阶段（Phase 0～22）实施并要求顺序验收，架构由 archcheck 工具强制约束依赖方向，另提供进程 Supervisor 做单次受控回退。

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

- ACP Engine 与 ModelProviderEngine 双引擎，对上层暴露同一组 Ports
- 人工审批与安全恢复：一次性票据、Worktree HEAD 校验、Executing 状态禁止自动重放
- SQLite 同事务提交状态/事件/Outbox，至少一次投递与幂等消费
- cargo 门禁与 archcheck 强制架构依赖规则

## 适用场景

- 为外部 Agent 进程或直接模型调用提供统一的执行生命周期托管
- 需要崩溃后安全对账与人工审批的长任务运行环境
- 本地部署带进程监督与受控回退的 Agent 服务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: > Rust 原生的 **Personal Agent Runtime**：管执行生命周期、权限、资源、审批、状态持久化与崩溃恢复，Agent 能力由可插拔 Engine 提供。
> L7: octog 不是模型 SDK，也不是某个 Coding Agent 的包装器。它把「Agent 执行过程中的安全与恢复」当成第一等问题：状态机、资源锁、审批票据、副作用账本、崩溃对账都必须能被检查和测试，而不是只写在文档里的承诺。
> L58: - **双引擎**：ACP Engine（外部 Agent 进程，官方 `agent-client-protocol` SDK）与 ModelProviderEngine（直接调用模型）。两者对上层暴露同一组 Ports。

## 星数曲线

```mermaid
xychart-beta
    title "octog/octog 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 15
    line [4, 12, 14, 14]
```

2026-12-21 4 → 2026-12-29 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e0f46f3168da` · [字段定义](../../DATASET.md)*
