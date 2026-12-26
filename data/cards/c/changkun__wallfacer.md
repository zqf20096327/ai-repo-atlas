# changkun/wallfacer

⭐ 118 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/changkun/wallfacer) · [官网](https://changkun.de/tools/wallfacer/) · 个人维护

**本地运行的多 agent 编码任务看板与自动化平台**

用 Go 编写的自主工程平台，本地运行、开源（MIT）。工作流：在聊天中讨论想法，写成 spec 并拆分为任务，看板按状态列展示每个任务；每个任务由一个 agent 在独立分支副本中执行，另一 agent 可测试、多个可评审，接受后提交合并。每一步可开关控制自动化程度；支持定时任务与无人值守自动化。未到 1.0，命令、设置、HTTP API 与 ~/.wallfacer/ 文件结构在版本间可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任务看板：每个任务独立 agent 与分支，文件不受影响，多任务并行
- spec→任务拆分与依赖编排，定时任务与自动化执行
- diff、agent 步骤、摘要、成本与耗时展示，可逐行评论继续对话
- 复用已有 agent 账号：Claude Code、Codex、Cursor、OpenCode、Pi

## 适用场景

- 把想法拆成任务后让多个 agent 并行实现并互相测试评审
- 设定定时任务让 agent 无人值守地执行、测试、提交循环
- 用看板集中管理多个编码 agent 的任务状态与成本

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: Wallfacer is an autonomous engineering platform. Agents write code faster than anyone can read it, so it brings the
> L15: It is open source and runs on your computer. The agents are the ones you already use: Claude Code, Codex, Cursor, O

## 星数曲线

```mermaid
xychart-beta
    title "changkun/wallfacer 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-26"]
    y-axis "stars" 114 --> 119
    line [115, 116, 117, 118, 118]
```

2026-11-27 115 → 2026-12-26 118（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `72b583d04fc0` · [字段定义](../../DATASET.md)*
