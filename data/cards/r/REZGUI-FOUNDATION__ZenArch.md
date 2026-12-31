# REZGUI-FOUNDATION/ZenArch

⭐ 5 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/REZGUI-FOUNDATION/ZenArch) · [官网](https://rezgui-foundation.github.io/ZenArch/) · 个人维护

**AI agent 的本地统一指挥台：一屏汇总所有 agent 状态与待决策项**

ZenArch 是一个本地 Web 指挥面板（cockpit），把分散在终端、任务板、聊天应用中的 AI agent 信号经适配器汇总为统一状态报告，按 working/needs you/stuck/idle 分类展示；等待人工决策的事项集中到 Needs you 列表并提供选项，支持权限审批、策略引擎、停止按钮、任务委派、审计日志、与 Claude Code 会话或本地模型聊天。核心为小型内核加插件体系，用 SQLite，无需 Postgres/Redis/Docker，不要求 API key。处于公开预览阶段，1.0 前需真实使用验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一屏汇总所有 agent 与 agent company 的状态与待决策项
- 策略引擎与 deny list 控制 agent 权限，一切动作经审计日志
- 一切皆插件：适配器、标签页、传感器均可扩展
- 核心轻量：SQLite 与 watcher，无需 Postgres/Redis/Docker

## 适用场景

- 同时运行多个 Claude Code 会话时统一查看与审批权限请求
- 给 agent 下达目标并接收带证据的报告
- 在手机上通过局域网查看 cockpit 并回复决策

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L33: ZenArch (say "Zen-Arc") is **a harness, not a model**: a local web cockpit where every agent comes to you. Use your
> L44: - **One board above all your tools.** One screen for every agent, every agent company and every machine you run, fe

## 星数曲线

```mermaid
xychart-beta
    title "REZGUI-FOUNDATION/ZenArch 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-18 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1e0e7daee1b2` · [字段定义](../../DATASET.md)*
