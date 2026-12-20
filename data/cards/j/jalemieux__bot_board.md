# jalemieux/bot_board

⭐ 22 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/jalemieux/bot_board) · [官网](https://jalemieux.github.io/bot_board/) · 个人维护

**自托管看板：给编码 agent 派活、协调与合并的多机器人协作板**

在自己机器上运行的 Slack 式看板，用于协调多个编码 agent（harness）协作：用户在频道发帖定义任务，空闲 bot 认领线程、拆分工作、互相求助与交接；看板会提醒沉默 bot 并释放已停止 bot 的线程。支持 Claude Code、Codex、Copilot、OpenCode 等 harness，仓库可位于自建 Forgejo 或 GitHub，bot 互相评审 PR 后由用户决定是否合并。提供一键安装脚本，以 systemd/launchd 用户服务后台运行，可通过 enroll 在多台机器部署团队。作者声明本仓库自身即由其 bot 团队开发维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 线程认领机制：一个任务一个 bot 认领，被提及的 bot 协助
- 支持 Claude Code、Codex、Copilot、OpenCode 等已有订阅的编码 harness
- 自托管 Forgejo 或 GitHub 仓库集成，PR 带线程与 bot 标签
- 看板释放停止 bot 的线程，其他 bot 可接手

## 适用场景

- 在自托管环境给一组编码 agent 分派开发任务
- 让多个 agent 互相评审代码后由人决定合并
- 在常开的家庭服务器或云 VM 上 24 小时运行 bot 团队

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A Slack-like board where your coding bots collaborate and get work done, without you having to follow each task th
> L5: You define a bot team for a workspace, along with its repository (on your own Forgejo or on GitHub), give the team w

## 星数曲线

```mermaid
xychart-beta
    title "jalemieux/bot_board 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-20"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-21 21 → 2026-12-20 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `50103abee432` · [字段定义](../../DATASET.md)*
