# shadok-ai/shadok-ai

⭐ 18 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/shadok-ai/shadok-ai) · [官网](https://shadok.ai) · 个人维护

**在既有 Claude 订阅上并行运行与调度多个 Claude Code agent 的驾驶舱**

基于 Node 的 Web 驾驶舱，用 npx 启动，在用户已有的 Claude 订阅上并行驱动多个真实 claude CLI 会话；支持 Telegram 镜像远程应答、定时任务与不调用模型的零 token 守卫、git worktree 隔离、角色护栏（如禁止 git commit）、秘密保管库与 5h/7d 配额计量。前置要求 Node ≥ 20 与 claude CLI（首启可代装），可选 tmux 保活；许可为 AGPL-3.0。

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

- 并行运行多个 claude CLI 会话，浏览器与 Telegram 状态实时同步
- 定时任务配零 token 守卫：无事发生则不调用模型
- agent 默认获得独立 git worktree 与分支，避免并行冲突
- 档案（profile）捆绑角色提示词、权限护栏、模型与秘密注入

## 适用场景

- 同时跑多个 Claude Code 会话并在手机上批准其提问
- 把固定提示词挂到 cron 定时执行并控制 token 开销
- 为并行 agent 分配角色、护栏与秘密，隔离各自的 git 分支

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14:  <code>npx shadok-ai</code>
> L54: **Prerequisites:** Node ≥ 20. shadok-ai drives the
> L79: - **Channels** — one `claude` process each, running in parallel. Renaming,

## 星数曲线

```mermaid
xychart-beta
    title "shadok-ai/shadok-ai 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-25"]
    y-axis "stars" 13 --> 19
    line [15, 14, 15, 17, 18, 18]
```

2026-11-26 15 → 2026-12-25 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `61095616f954` · [字段定义](../../DATASET.md)*
