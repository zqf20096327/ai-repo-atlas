# volekerb/hivemill

⭐ 46 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/volekerb/hivemill) · [官网](https://hivemill.dev) · 个人维护

**自托管 Claude Code 代理运行器：证明门与评判合并**

以 Go 编写的自托管运行器，为 Claude Code 会话提供编排：每个任务一个会话实现变更并开 PR，Stop-hook 门在会话停止前重跑 test:/cmd: 形式的验收证明，再由一个全新只读评判会话将 diff 中每个行为变化映射到验收标准并给出 MERGE/REJECT/HOLD 判定，代码侧机械合并。包含规划器、任务预算与用量上限、daemon 守护、会话恢复与 SQLite/Litestream 备份、所有者问题队列与晨报。面向用 GitHub 仓库管理开发流程的团队或个人。旧版 Python 多代理管线已暂停并将移除；web UI 属旧管线，不显示 runner 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每任务一个 Claude Code 会话，验收标准须命名 test:/cmd:/flow:/manual: 证明
- 只读评判会话将 diff 行为变化映射到标准，输出 MERGE/REJECT/HOLD
- 按任务/项目/日的预算与 Claude 计划 5 小时、7 天用量上限控制成本
- daemon 每分钟一轮，支持重启后会话恢复与 SQLite/Litestream 备份

## 适用场景

- 按验收标准自动化 PR 的实现、审查与合并流程
- 为每个合并 PR 追踪成本与用时报告
- 在笔记本、homelab 或服务器上无人值守运行开发代理

## 场景标签

`编码 Agent` `代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Every merged PR proven against its spec, at a known cost. A self-hosted runner for Claude Code: one session per tas
> L40: There are three AI roles. A deterministic Go runner, `hivemill`, does everything else.

## 星数曲线

```mermaid
xychart-beta
    title "volekerb/hivemill 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1 --> 50
    line [5, 8, 17, 28, 30, 33, 34, 35, 38, 39, 40, 42, 43, 44, 46, 46]
```

2026-11-01 5 → 2026-12-06 46（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `82b2d5b1e358` · [字段定义](../../DATASET.md)*
