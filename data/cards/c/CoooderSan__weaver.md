# CoooderSan/weaver

⭐ 7 · Java · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/CoooderSan/weaver) · 个人维护 · 中文 README

**自托管 agent 控制平面：管理版本、部署、运行与审计**

Weaver 是一个自托管的 agent 控制平面（Java + PostgreSQL + Node），负责 agent 元数据、不可变版本、部署、运行记录、审计与外部调用 API，模型执行委托给固定的 Pi Runtime，通过 provider 中立的适配器端口接入。提供 invocation key 的 REST 调用（幂等重试、可选同步等待、SSE 事件、多轮会话）、MCP 集成让既有 REST 服务成为工具、可选 Kubernetes 运行时池，以及中英双语 React 控制台。README 标注为实验性预览，生产加固仍在路线图上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 摘要寻址的不可变版本，数据库触发器拒绝更新或删除
- admission 回执 + fencing lease 的受信准入机制
- 通过 MCP 将既有业务 REST 服务接入为 agent 工具
- 游标有序的事件/证据/工件运行记录，支持崩溃恢复

## 适用场景

- 在自己的服务器上私有部署 agent 平台
- 把 agent 当作 API 提供给业务服务调用
- 让现有业务系统通过 MCP 被 agent 调用而无需重写

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: **A self-hosted agent control plane on the lightweight Pi runtime — attach your own runtimes and
> L15: Weaver owns agent metadata, immutable agent versions, deployments, runs, audit, and the external
> L16: invocation API, and delegates model execution to a runtime behind a narrow adapter port — today a

## 星数曲线

```mermaid
xychart-beta
    title "CoooderSan/weaver 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-04 7 → 2026-12-05 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f849c160dceb` · [字段定义](../../DATASET.md)*
