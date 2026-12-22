# shadok-ai/shadok-ai

⭐ 18 · TypeScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/shadok-ai/shadok-ai) · [官网](https://shadok.ai) · 个人维护

**给开发者并行调度 Claude Code agent 的驾驶舱，含定时与 Telegram 问答**

基于 Node.js 的 Web 控制面板，用 npx 启动，可在浏览器与 Telegram 中并行管理多个真实 claude CLI 会话。agent 可互相派生（各自 git worktree 与分支隔离）、按计划定时运行，guard 不经模型即可执行、无输出时零 token 消耗。支持按 profile 配置角色提示词、权限护栏（如禁止 git commit）、注入 secrets、按 agent 选模型与配额窗口计量；权限与多选提问转为可点击卡片。前置条件 Node ≥ 20 与用户自己的 Claude 订阅登录，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行运行多个 claude CLI 会话，agent 可派生子 agent 并分派 worktree/分支
- 定时运行 guard 不经模型，静默日零 token 消耗
- profile 权限护栏、secrets vault 注入与 5h/7d 配额窗口计量
- Telegram topic 镜像会话，权限提问转为可点击卡片

## 适用场景

- 同时管理多个 Claude Code agent 并行改代码
- 给 agent 定时任务，无输出时不消耗订阅额度
- 离开工位时通过 Telegram 回答 agent 的提问

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Run real Claude Code sessions side by side,
> L54: **Prerequisites:** Node ≥ 20. shadok-ai drives the
> L115: - **Worktree isolation** — spawned agents get their own git worktree and branch

## 星数曲线

```mermaid
xychart-beta
    title "shadok-ai/shadok-ai 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-22"]
    y-axis "stars" 13 --> 19
    line [15, 14, 15, 17, 18, 18]
```

2026-11-23 15 → 2026-12-22 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `32493e41fd77` · [字段定义](../../DATASET.md)*
