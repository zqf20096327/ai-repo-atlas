# changkun/wallfacer

⭐ 118 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/changkun/wallfacer) · [官网](https://changkun.de/tools/wallfacer/) · 个人维护

**自主工程平台：对话、规格、任务看板到代码的多层 agent 编排**

Go 编写的本地运行自主工程平台，将聊天探索、markdown 规格树、任务看板与代码编辑连成连续工作流。规格具有七态生命周期并可拆解派发为任务，每个任务在独立 git worktree 中以宿主进程执行，agent 角色流水线覆盖实现、测试、提交信息与监督摘要；提供事件时间线、diff 审查、token 用量与成本追踪。通过可插拔 harness 层接入多种编码 agent CLI，自主程度可按任务调节。当前为 pre-1.0，API 与磁盘布局可能在版本间变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Chat→Spec→Task→Code 四层抽象可随项目演进切换
- 每任务独立 git worktree，支持多 agent 并行执行
- 七态规格生命周期与依赖 DAG、原子派发与撤销
- 事件时间线、diff 审查、逐回合 token 用量与成本记录

## 适用场景

- 在本地并行运行多个编码 agent 并统一协调
- 将想法先结构化为规格再拆解执行
- 在接受 agent 产出前审查时间线与 diff

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: Wallfacer is an autonomous engineering platform that works across multiple levels of abstraction. Start with a conv
> L41: **Harness flexibility.** Works with Claude Code, Codex, Cursor, OpenCode, and Pi through a pluggable harness layer.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `f64e361d42f8` · [字段定义](../../DATASET.md)*
