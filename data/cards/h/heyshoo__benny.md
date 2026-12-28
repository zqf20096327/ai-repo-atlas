# heyshoo/benny

⭐ 4 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/heyshoo/benny) · [官网](https://benny.heyshoo.in) · 个人维护

**自托管的 GitHub AI 软件工程师：在 issue 里指派研究、写码、开 PR**

以 GitHub App 形式部署的个人项目：在 issue 中 @提及后，agent 与用户往返讨论形成需求，随后在独立分支提交代码并开 PR。每个 issue 线程对应一个 Durable Object，休眠等待提及或定时任务唤醒；提交通过 GitHub API 完成，不 clone 仓库。提供两套 harness（生产用 Claude Code 容器，开发用 pi-durable），共写权限校验、30 分钟运行上限与 [INPUT_REQUIRED] 标记机制。作者声明为实验性参考实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每 issue 一个持久化 Durable Object agent，随提及或 cron 唤醒
- 提交经 GitHub API 完成，文件存于 Durable Objects，无 git clone
- 写入操作需有 write 权限成员的提及，PR 仅创建不合并
- 每条回复附使用量脚注（时长、token、工具调用数）

## 适用场景

- 在 GitHub issue 里指派 agent 调研问题并起草需求
- 让 agent 在自己的分支上改代码、跑测试并开 PR
- 用定时任务让 agent 每天发布合并进展摘要

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A persistent, self-hosted AI software engineer made for GitHub.** An open-source alternative to Devin, Capy and Fa
> L44: - **The primitives already exist.** Issues take the tasks, pull requests handle review, projects cover planning, wi
> L85: - **One agent per thread.** Each issue or PR gets its own `PiAgent` Durable Object. It sleeps between messages and 

## 星数曲线

```mermaid
xychart-beta
    title "heyshoo/benny 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-28"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-28 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `76b11d7cd3a9` · [字段定义](../../DATASET.md)*
