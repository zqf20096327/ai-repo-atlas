# volekerb/hivemill

⭐ 50 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/volekerb/hivemill) · [官网](https://hivemill.dev) · 个人维护

**自托管 Claude Code agent 运行器：以证明与裁判把关 PR 合并**

用 Go 编写的自托管运行器，为 Claude Code agent 会话提供任务级编排与合并把关：每个验收标准须命名其证明（test:/cmd:/flow:/manual:），Stop-hook 门在会话停止前重跑全部证明，由新开只读 judge 会话将 diff 的每处行为变更映射到标准并给出 MERGE/REJECT/HOLD，通过后机械合并。四个 AI 角色（boss/planner/task session/judge）+ 无模型参与的确定性 runner；提供每任务预算、用量上限、daemon 守护、会话恢复与备份。需 Linux/macOS、Go 构建、git、已登录的 Claude Code 与 gh、herdr-core。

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

- spec gate + Stop-hook 门自动重跑 test:/cmd: 证明
- fresh 只读 judge 会话映射全部行为变更并给出 MERGE/REJECT/HOLD
- 每任务预算、项目日/周上限与 Claude 计划 5 小时/7 天用量控制
- daemon/systemd/launchd 无人值守运行，重启后 reconcile 恢复会话

## 适用场景

- 让 Claude Code agent 按验收标准自动完成 PR 并被证明把关后合并
- 控制多 agent 开发的成本与用量上限
- 笔记本/homelab/服务器上无人值守运行 agent 软件工厂
- 审计每个合并 PR 的行为变更是否都有对应标准

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Every merged PR proven against its spec, at a known cost. A self-hosted runner for Claude Code: one session per tas
> L7:  Go (the runner)
> L61: Needs: Linux or macOS, Go 1.27 to build, git, a logged-in Claude Code, a logged-in `gh`, and herdr-core (`hc`), whi

## 星数曲线

```mermaid
xychart-beta
    title "volekerb/hivemill 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5 --> 50
    line [8, 17, 28, 30, 33, 34, 35, 38, 39, 40, 42, 43, 44, 46, 47, 47]
```

2026-11-08 8 → 2026-12-08 47（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9651b4291427` · [字段定义](../../DATASET.md)*
