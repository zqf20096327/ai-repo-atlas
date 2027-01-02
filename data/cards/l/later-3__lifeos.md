# later-3/lifeos

⭐ 22 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/later-3/lifeos) · 个人维护 · 中文 README

**给个人的本地优先多 Agent 协作工作台**

由交互协议与 Agent 工作台两部分构成的长时人机协作系统：以任务为工作单元，任务携带目标、计划、日志与状态；Agent 在独立 git worktree 中改动代码，合并操作留给用户决定；提供任务内代码/文档 diff 同屏评审、注释标注、30 个 agent 工具（含 agent 间 send/delegate）与四层记忆。所有数据保存在本地 ~/.lifeos 目录，无账号无云服务。要求 Node.js ≥22.19 与 pnpm。作者自述处于早期、为其个人日常工作而构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任务粒度协作：任务携带目标/计划/日志/状态，每个任务绑定独立 git worktree
- agent 间协作：lifeos_send 交接工作、lifeos_delegate 并行派发子任务
- 30 个 agent 工具与四层记忆（agent×项目/项目共享/agent/用户）
- 本地优先：会话、记忆、文档均存于 ~/./.lifeos，无账号无云端

## 适用场景

- 以任务为单元管理与多个 AI agent 的长期协作
- 在本地磁盘沉淀与 agent 协作的规范、案例与记忆
- 在一屏内评审 agent 产出的代码与文档变更并批注回传

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L21: Life OS is a long-running collaboration system between you and a set of AI agents. It is built from two parts: an *
> L30: |Multi-agent: agents delegate to each other and report back|One assistant with plugins|
> L112: - **Agents that hand work to each other** — `lifeos_send` hands work off and delivers the reply back into the orig

## 星数曲线

```mermaid
xychart-beta
    title "later-3/lifeos 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 23
    line [21, 22, 21, 22, 22]
```

2026-12-04 21 → 2027-01-02 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `2ad3aa074b48` · [字段定义](../../DATASET.md)*
