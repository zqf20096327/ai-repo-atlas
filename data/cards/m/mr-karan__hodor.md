# mr-karan/hodor

⭐ 118 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/mr-karan/hodor) · 个人维护

**AI 代码审查 Agent：自动审查 GitHub/GitLab PR 与本地 diff**

面向 GitHub PR、GitLab MR、Gitea/Forgejo PR 及本地 git diff 的 LLM 代码审查工具。检出代码后给 agent 提供只读检查工具（git_diff/read/grep/find/ls），要求其输出结构化发现，以行内评论与摘要形式回贴或本地打印。支持增量审查（区分新旧发现）、修复确认回读、安全审查 profile、模型与推理强度可配，CI 中可推送 Prometheus 指标（token 用量、成本、发现分级）。通过 npm/npx 运行或 Docker 镜像部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

-  confined 检查工具（git_diff/read/grep/find/ls）驱动的多步 agent 审查
- 增量审查：区分新发现与未解决的既有线程，支持修复确认
- --profile security 提供安全漏洞专项审查（opt-in）
- CI 指标推送：token/成本/turn/工具调用/发现分级至 Prometheus 或 VictoriaMetrics

## 适用场景

- CI 中自动审查每个 PR/MR 并回贴行内评论
- 推送前本地审查未提交改动
- 安全专项审查任务（--profile security）
- 用 Grafana 面板跟踪审查成本与发现指标

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: > Agentic code reviewer for GitHub PRs, GitLab MRs, Gitea/Forgejo PRs, and local diffs.
> L5: Hodor checks out the change, gives an LLM agent confined inspection tools (`git_diff`, `read`, `grep`, `find`, `ls`)

## 星数曲线

```mermaid
xychart-beta
    title "mr-karan/hodor 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-29", "2026-12-05"]
    y-axis "stars" 111 --> 119
    line [114, 112, 115, 116, 117, 118, 118]
```

2026-11-02 114 → 2026-12-05 118（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d2af83d01850` · [字段定义](../../DATASET.md)*
