# theonly1me/shadowclone

⭐ 29 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/theonly1me/shadowclone) · [官网](https://shadowclone.co) · 个人维护

**给编码 agent 统一管理技能、项目与运行位置的本地控制平面**

shadowclone 是一个运行在本机的编码 agent 控制平面，MIT 许可，无需账号与服务器。它把统一的技能与指令分发到用户已使用的多个 agent（Claude Code、Codex、Cursor、Pi、Antigravity、OpenCode），从历史会话中把反复出现的纠正提炼为可读、可编辑、可撤销的技能文件；项目以私有 Git 文件夹保存计划、决策与交接，多个 agent 通过共享看板认领任务；任务可在本机 tmux、Docker 克隆容器、GitHub Actions bot 或手机（经 Tailscale）上运行。它本身不是编码 agent 也不是模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套技能与指令同步到全部六个受支持的 agent
- 从历史会话学习纠正并生成可读可撤销的规则文件
- lead/worker 模式并行派发任务，最多 4 个 worker
- 克隆任务在自有机器的 Docker 容器中运行并产出 PR

## 适用场景

- 在多个编码 agent 间共享同一套技能与纠正规则
- 让多个 agent 协作完成同一项目的不同任务
- 离开电脑时用 Docker 克隆在后台修测试并开 PR
- 在 GitHub 上用 Actions bot 处理 issue 与 review

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: ## A control plane for coding agents
> L16: A control plane decides and coordinates, and another part does the work. Your agents do the work: they read code, w
> L24: **What it is not.** shadowclone is not a coding agent and not a model. It writes no code. It is not a harness: each

## 星数曲线

```mermaid
xychart-beta
    title "theonly1me/shadowclone 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-20"]
    y-axis "stars" 25 --> 32
    line [26, 27, 28, 29, 31, 30, 29, 29]
```

2026-11-21 26 → 2026-12-20 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e2990617fc24` · [字段定义](../../DATASET.md)*
