# whyiyhw/seek

⭐ 24 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/whyiyhw/seek) · [官网](https://seek.whyiyhw.com) · 个人维护 · 中文 README

**本地编码 agent 平台：规划、子代理、定时与记忆，单 Go 二进制**

以单个静态 Go 二进制（约 6 MB，无守护进程、无 Python/Node 运行时）分发的本地编码 agent 平台，提供终端 TUI、浏览器、IDE（ACP/Zed）与无人值守任务四种入口。关键机制包括：/plan 门控的先规划后执行流程、在独立 git worktree 中并行运行的子代理团队、基于 OS 调度器的 cron 无人值守任务、会话蒸馏为 SKILL.md 的技能机制，以及按成本分级的多 provider 路由（DeepSeek 优先）。限制：需自备各 provider 的 API key，无 seek 运营的后端。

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

- /plan 门控：analyze → propose → 批准 → 执行，未批准前只读
- 子代理在各 git worktree 中隔离并行，权限单调收窄
- 会话经 /distill 蒸馏为可人工审核安装的 SKILL.md
- MCP 客户端、三级记忆、每回合 git 快照与 /undo

## 适用场景

- 在终端或 Zed 编辑器中让 agent 规划并执行代码修改
- 夜间用 cron 无人值守跑任务并推送结果到手机
- 用廉价 lane 跑探索子代理、强 lane 写代码以降低成本
- 把完成的会话沉淀为可复用的技能文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: seek — a local agent platform: one binary, every surface, self-distilling, multiple cost lanes
> L13: - **Every surface.** Native terminal TUI · browser chat (`seek serve --frontend=web` — embedded page, SSE streaming
> L23: - **🧭 Plans before it acts** — `/plan` gates work behind `analyze → propose → you approve → execute`. Read-only unt

## 星数曲线

```mermaid
xychart-beta
    title "whyiyhw/seek 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `855ec2938d11` · [字段定义](../../DATASET.md)*
