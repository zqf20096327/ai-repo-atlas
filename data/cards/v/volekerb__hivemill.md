# volekerb/hivemill

⭐ 50 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/volekerb/hivemill) · [官网](https://hivemill.dev) · 个人维护

**自托管 Claude Code 代理运行器：带证明门与法官合并关卡**

以 Go 编写的自托管运行器，把 Claude Code 会话组织为一条软件流水线：每个任务一个会话，验收标准须指定证明（test/cmd/flow/manual），Stop-hook 门在会话停止前重跑全部证明，再由一个全新的只读 judge 会话将 diff 中每处行为变化映射到验收标准并给出 MERGE/REJECT/HOLD，全部通过后机械合并。含预算与用量上限、systemd/launchd 守护进程、会话恢复与备份。需已登录的 Claude Code、gh 与 herdr-core 会话宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个验收标准指定证明，Stop-hook 门由代码重跑 test/cmd 证明
- 全新只读 judge 会话列出 diff 全部行为变化并映射到标准，输出 MERGE/REJECT/HOLD
- 按任务/项目/日的预算与贴近 Claude 计划 5 小时、7 天上限的用量控制
- 守护进程提供 reconcile 会话恢复与 SQLite 快照/Litestream 备份

## 适用场景

- 让 Claude Code 代理流水线无人值守地处理任务队列
- 要求每个合并 PR 附带可复跑的验收证明
- 按任务与项目控制 Claude 用量与成本

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Every merged PR proven against its spec, at a known cost. A self-hosted runner for Claude Code: one session per tas
> L38: There are four AI roles. A deterministic Go runner, `hivemill`, does everything else.
> L59: Needs: Linux or macOS, Go 1.27 to build, git, a logged-in Claude Code, a logged-in `gh`, and herdr-core (`hc`), whi

## 星数曲线

```mermaid
xychart-beta
    title "volekerb/hivemill 星数(近 15 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 14 --> 53
    line [17, 28, 30, 33, 34, 35, 38, 39, 40, 42, 43, 44, 46, 47, 50]
```

2026-11-10 17 → 2026-12-09 50（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b1b0b0c86ee9` · [字段定义](../../DATASET.md)*
