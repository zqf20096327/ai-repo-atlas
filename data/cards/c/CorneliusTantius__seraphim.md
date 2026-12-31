# CorneliusTantius/seraphim

⭐ 6 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/CorneliusTantius/seraphim) · [官网](https://corneliustantius.github.io/seraphim/) · 个人维护

**本地自托管 AI agent：多智能体分工并随任务自我改进**

运行在用户自己电脑上的 AI agent 应用：用户与一个主 agent 对话，任务被分发给 Coder、Maker、Researcher 等子 agent 并行执行；每项任务由 judge 打分、librarian 记忆、builder 改进自身与子 agent。内置记忆保留与纠错、技能沉淀（把成功做法转为指南）、通过 MCP 连接 Linear/Notion/Slack，并以沙箱限制任务访问范围。需 Node 22.18+，从源码安装运行，Linux 需 bubblewrap，Windows 经 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并行执行任务，每个任务以卡片形式呈现
- 任务后自我评分与改进的闭环机制（judge/librarian/builder）
- 通过 MCP 连接 Linear、Notion、Slack 等外部服务
- 沙箱限制任务访问用户主目录的范围

## 适用场景

- 在自己电脑上部署一个可记忆、可自我改进的个人 AI agent
- 把多项任务并行交给不同角色的 agent 处理
- 通过 MCP 把 agent 接入 Linear、Notion、Slack 工作流

## 场景标签

`多智能体` `Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L6:  An AI agent on your own computer. You chat with one agent, it hands the work to others,
> L7:  and after every task it remembers, scores itself and improves.
> L43:  You ask Seraphim, it hands the work to an agent, then a judge scores it, a librarian remembers, and a builder impr

## 星数曲线

```mermaid
xychart-beta
    title "CorneliusTantius/seraphim 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-27 5 → 2026-12-31 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `647da3efd95e` · [字段定义](../../DATASET.md)*
