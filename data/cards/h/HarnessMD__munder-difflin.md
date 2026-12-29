# HarnessMD/munder-difflin

⭐ 10,766 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/HarnessMD/munder-difflin) · [官网](https://munderdiffl.in) · 组织维护

**在本地桌面编排一支可观看的 AI agent 办公室**

Munder Difflin 是一个桌面应用，把多个 AI agent 作为一支团队运行：用户雇佣 agent、指定角色与引擎，由编排者 Michael 分派任务。每个 agent 是真实 CLI 的终端进程（node-pty/xterm.js），通过本地 git 仓库的 inbox/outbox 机制通信，共享文件式记忆，支持看板任务、定时触发、webhook、MCP 工具、熔断与 token 预算。使用用户已有的订阅登录，不售模型访问。发布仅源码，需自行构建；另有不开源的付费 Pro 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十二种 CLI 引擎同办公室混用，含自定义命令
- agent 间通过本地 git 仓库 outbox/inbox 通信，仅应用提交
- 熔断器监控死循环、错误风暴与消费失控，可设 token 上限
- 定时触发与 webhook 接入外部任务

## 适用场景

- 用已有订阅在本地同时跑研究、写作、编码等多个 agent
- 为不同任务雇佣不同引擎与模型的 agent 并分派工作
- 通过定时或 webhook 让外部系统向 agent 团队投递任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L20: Munder Difflin is a desktop app that runs a team of AI agents as an office you can watch. You hire
> L24: - **Your subscriptions.** Each agent runs the real CLI you already use, signed in with your own plan.
> L66: 1. **Every agent is a real terminal process** (`node-pty`, shown with xterm.js) with its own

## 星数曲线

```mermaid
xychart-beta
    title "HarnessMD/munder-difflin 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 10134 --> 10823
    line [10191, 10246, 10321, 10397, 10429, 10444, 10475, 10494, 10531, 10557, 10571, 10576, 10592, 10630, 10641, 10658, 10665, 10676, 10691, 10702, 10719, 10725, 10734, 10750, 10755, 10766, 10766]
```

2026-11-30 10,191 → 2026-12-29 10,766（+575）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `fed86f8882c5` · [字段定义](../../DATASET.md)*
