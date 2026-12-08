# unstoppableweb/unstoppable-code

⭐ 92 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/unstoppableweb/unstoppable-code) · [官网](https://unstoppable.ai) · 组织维护

**并行运行多个编码 agent 的 AI IDE，含移动端提醒**

一款桌面/移动端应用，让用户在单一 IDE 中并行运行多个编码 agent（Claude Code、Codex、Cursor、本地模型），每个任务使用独立 worktree、终端和浏览器。提供多模型混合工作流编排、订阅额度用尽时切换 provider、定时任务流水线、手机推送与远程回复，以及自托管服务器（Docker Compose）。客户端与服务器源码以 MIT 许可发布，但部分托管服务（如云聊天）闭源，仓库不接受 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并行运行，每个任务独立 worktree、终端和浏览器
- 混合模型工作流：不同步骤分配不同模型并可分享给团队
- 额度受限时切换 provider 或经自有 AI 网关（如 OpenRouter）继续
- 移动端推送回复与定时流水线

## 适用场景

- 同时让多个编码 agent 在不同仓库并行干活
- 在不同模型订阅之间切换以继续未完成任务
- 用手机远程审批和回复正在运行的 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Run a fleet of coding agents without babysitting them.
> L52: - **Every agent, on your subscription:** run Claude Code, Codex, and Cursor on
> L69: The desktop and mobile apps and our server are MIT-licensed, and you can run

## 星数曲线

```mermaid
xychart-beta
    title "unstoppableweb/unstoppable-code 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 23 --> 98
    line [29, 30, 31, 32, 34, 35, 36, 57, 66, 67, 71, 72, 75, 80, 83, 84, 87, 88, 89, 91, 92, 92]
```

2026-11-08 29 → 2026-12-08 92（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `034780f67f46` · [字段定义](../../DATASET.md)*
