# Venutian/botyard

⭐ 3 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Venutian/botyard) · [官网](https://github.com/Venutian/botyard/blob/main/docs/getting-started.md) · 个人维护

**在本地电脑编排 AI 编码 agent 干活，3D 地图可视化管控**

在用户自己电脑上运行的一套 AI 编码 agent 编排程序：引擎接收任务，交给构建 bot 完成，再由另一个 bot 用不同模型检查，分歧时询问用户裁决，最终产出可读的 commit；每条工作在项目独立 worktree 分支进行，不直接推送。提供浏览器端 crew 地图与 3D yard 视图、Android 手机应用、定时例程、用量与周限额记录。支持 Claude、Codex、Gemini 与通过 OpenCode 的免费模型，免费模型无需账号。桌面应用覆盖 Windows/macOS/Linux，源码运行需 Node.js 22.13+ 与 Git。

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

- 构建-检查双 bot 流程，分歧时交用户裁决后合并
- 每任务独立 worktree 文件夹与分支，产物以 commit 呈现等待确认
- crew 地图与 3D yard 可视化，每条运行记录耗时与用量
- 桌面应用（Windows/macOS/Linux）加 Android 手机端远程查看与派单

## 适用场景

- 让多个 AI 编码 agent 分工处理自己项目的任务
- 在手机上跟进和指挥家里的 agent 团队
- 用免费模型零账号搭建第一个 agent 工作流
- 按周限额控制 agent 订阅用量

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: Botyard is not a viewer of your coding-agent sessions. It is the thing that runs the work: an
> L53: - **The engine.** It keeps the jobs, hands each one to a bot, starts the bot's AI tool in the job's
> L60: Bots run on the AI tools you already have: Claude, Codex, Gemini, and free models through OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "Venutian/botyard 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `21cb35ffe6e3` · [字段定义](../../DATASET.md)*
