# matrixorigin/Astra

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/matrixorigin/Astra) · 组织维护

**企业级 agent 的自托管运行时：管上下文、权限与执行**

面向企业的自托管 agent 运行时，将长时 agent 任务（Work）的上下文组装、策略准入、执行与审计纳入运行时本身：每次模型请求由可 EXPLAIN 的预算化流水线组装，每次尝试留下可检查、可 diff、可回滚的证据；执行由绑定用户的 Runner 在私有环境中完成，Server 只协调。单二进制提供 CLI/TUI/Server，附 Web 仪表盘与 TypeScript SDK，BYOK 接任意模型端点。可选集成 Jev 判断模型；当前处于 1.0 前活跃开发期，接口可能变动。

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

- Context Pipeline 五阶段上下文组装（Plan/Bind/Optimize/Execute/Feedback），EXPLAIN ANALYZE 可检查
- Server 准入 + User Runner 执行的边界设计，代码与凭证留在私有环境
- 单二进制交付 CLI、TUI、Server，另有 Web 仪表盘与 TypeScript SDK
- 可选 Jev 判断层，普通 LLM 可通过共享契约承担同一角色

## 适用场景

- 为跨用户/应用/信任边界的共享 agent 搭建治理型基础设施
- 私有仓库与内网系统不能暴露给托管 agent 时的执行边界方案
- 长时任务需要断点恢复、重试与审计追踪的企业场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: Astra is a self-hosted runtime for long-running agent Work. Every model
> L96: Use Astra when an agent becomes shared infrastructure across users,

## 星数曲线

```mermaid
xychart-beta
    title "matrixorigin/Astra 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-05", "2026-12-22"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-23 36 → 2026-12-22 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3723d06172b5` · [字段定义](../../DATASET.md)*
