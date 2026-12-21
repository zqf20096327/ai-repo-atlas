# theagentplane/tokenops

⭐ 85 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/theagentplane/tokenops) · [官网](https://tokenops.theagentplane.org) · 组织维护

**为多智能体运行的 token 消耗设预算并在每次模型调用前强制执行**

TokenOps 以单个完整 agent 运行为治理单位：为整个工作流设定一份预算，在每次模型调用与工具调用前检查，超限抛出 Halt 停止，内置十种策略可自行扩展。同一预算可跨进程共享，通过外置控制平面（agentplane-control-plane）存放配置与账本。附带 doctor 工具读取本地会话日志分析 token 开销原因，并提供面向 Claude Code、Codex、Cursor 等 9 个编码代理的插件与 saver 模式。需要 Python 3.10+，无服务器模式不需要 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- run 级预算：整个多步工作流共享一份预算，每次模型调用前强制检查
- 十种内置策略（位于 docs/policies/），支持自定义扩展
- 通过控制平面实现跨进程共享预算与共享账本
- doctor 工具读取本地会话日志，定位最贵 prompt/会话与缓存失效等开销原因

## 适用场景

- 防止多步 agent 工作流的 token 开销失控
- 多个 agent 进程共享同一份运行预算
- 分析个人编码助手的用量花在哪里并给出省钱调整

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L37: a single budget for the whole workflow and enforces it before every step,
> L205: TokenOps is not a gateway or a tracing dashboard. It governs the **run**, a full agent workflow, and sits alongsid
> L238: |**TokenOps (this package)**|the governors: policies, pricing, the ledger view, the hook|a server, a database, a U

## 星数曲线

```mermaid
xychart-beta
    title "theagentplane/tokenops 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-21"]
    y-axis "stars" 83 --> 86
    line [84, 85, 85]
```

2026-11-22 84 → 2026-12-21 85（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8496677c1627` · [字段定义](../../DATASET.md)*
