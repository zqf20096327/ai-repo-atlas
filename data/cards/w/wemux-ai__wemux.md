# wemux-ai/wemux

⭐ 194 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/wemux-ai/wemux) · [官网](https://wemux.ai) · 组织维护 · 中文 README

**给团队用的自托管 AI agent 编排与交付平台**

开源的 agent 协作平台：控制面负责规划、路由与审查，编码任务在用户自有机器的 worker 守护进程中于隔离 Git worktree 执行，模型密钥留在 worker 侧（BYOK），结果以 diff 形式回到人工审查。社区版包含 web 控制台、kanban 任务、agent 角色配置、飞书/Slack 等 IM 渠道接入、多节点 mesh（easytier）及 Electron/React Native 客户端；托管模型网关、计费、云节点池为独立商业服务，不含在本仓库。需要 Node.js 20+、pnpm 10+、Docker（Postgres）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- worker-first 架构：任务在自有机器的隔离 worktree 执行，代码不出本机
- 主 agent 理解需求并路由、派发、验证，人工保留最终审查与合并权
- IM 渠道接入：飞书、Slack、钉钉、企业微信、微信、WhatsApp
- 支持 Electron 桌面端与 React Native 移动端（Android/iOS）客户端

## 适用场景

- 团队自托管一套平台，让 AI agent 在本地 worktree 中完成编码任务
- 通过飞书/Slack 等 IM 通道直接向 agent 下达任务
- 多台自有机器组 mesh，按能力路由 worker 执行任务

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: Wemux is an open-source agent collaboration platform. It orchestrates AI agents that execute real coding work on **
> L49: - **Worker-first execution** — code tasks run on worker daemons in isolated worktrees/branches; the control plane n
> L56: - **BYOK model config** — agents run on your own model keys via OpenCode/Claude Code/Codex runtimes on the worker.

## 星数曲线

```mermaid
xychart-beta
    title "wemux-ai/wemux 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-24"]
    y-axis "stars" 186 --> 195
    line [187, 189, 188, 189, 190, 191, 192, 193, 194, 194]
```

2026-11-25 187 → 2026-12-24 194（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `825cd39c8c35` · [字段定义](../../DATASET.md)*
