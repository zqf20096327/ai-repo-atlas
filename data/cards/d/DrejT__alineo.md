# DrejT/alineo

⭐ 49 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/DrejT/alineo) · [官网](https://alineo.tech) · 个人维护

**沙箱化 AI agent 集群的控制平面：运行/分叉/暂停/检查点**

alineo 提供一个管理多沙箱 agent 的控制平面，包含 TypeScript SDK、守护进程 alineod 与 CLI。核心能力包括从运行中的 agent 分叉子沙箱（保留磁盘上的 checkout 与已装包）、中途转向/暂停/恢复、守护进程崩溃后通过账本重放重连、对高风险工具调用与网络出口做人工审批门控，以及将所有执行与工具调用记录到 SQLite 或 Postgres 账本。agent 运行于 OpenSandbox 容器内，可本地运行、无需账号，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从运行中沙箱分叉子 agent，保留 checkout 与已安装包
- 中途转向/暂停/恢复，无需重启
- alineod 崩溃后重放账本并重挂在途任务
- 工具调用与网络出口人工审批门控及审计账本

## 适用场景

- 并行运行多个代码审查 agent 并合并各自结论
- 对 agent 的危险操作设置人工审批闸口
- 审计并持久化记录每个 agent 的执行与工具调用

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A control plane for swarms of sandboxed agents.**
> L55: |`alineo`|Run Pi coding agents in sandbox containers|
> L73: Agent products give you one agent. Sandbox providers give you a box. alineo is the layer between them: it runs many

## 星数曲线

```mermaid
xychart-beta
    title "DrejT/alineo 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-25", "2026-12-26", "2026-12-31"]
    y-axis "stars" 44 --> 50
    line [45, 46, 47, 49, 49]
```

2026-12-02 45 → 2026-12-31 49（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7b386691fcf3` · [字段定义](../../DATASET.md)*
