# OpenHands/OpenHands

⭐ 95,775 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**面向开发者的自托管编码 agent 控制中心**

自托管的开发者控制中心：在统一前端启动对话与自动化，驱动 OpenHands、Claude Code、Codex、Gemini CLI、Pi、OpenCode 或任何 ACP 兼容 agent。后端可本地运行、Docker 容器、VM 或 OpenHands Cloud/Enterprise 基础设施，且可在不丢失焦点的情况下切换。核心机制包括 Agent Server（单机多 agent 的 REST API）与 Automation Server（按计划或 webhook 触发任务），并集成 Slack、GitHub、Linear、Notion 等服务。提供无沙箱、Docker 沙箱、多沙箱与源码四种安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 63,461 位贡献者
- 涨星:近 1 天 **+101**(自 20261016 起算)
- 安装:npm 包 `@openhands/agent-canvas` 月下载 17,530

## 能力要点

- 接入 OpenHands、Claude Code、Codex、Gemini CLI、Pi、OpenCode 及任何 ACP 兼容 agent
- 支持本地、Docker、VM、云等多种 agent 后端并可切换
- Automation Server 支持按计划或 webhook 事件运行自动化
- Bring your own model：可配置任意 LLM

## 适用场景

- 把 GitHub issue 自动分解为任务
- 生成报告并自动发布到 Slack
- 团队共享一个 Agent Server 做代码评审与依赖更新
- 多容器隔离并行运行多个编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L197: Agent Canvas is powered by the OpenHands Agent Server, a REST API for running multiple agents on a single machine.
> L216: |`OpenHands/OpenHands`|Agent Canvas frontend, user-facing control center, backend selection, and local-stack orche

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 93468 --> 95837
    line [93665, 93759, 93846, 93922, 93962, 94075, 94165, 94336, 94414, 94461, 94498, 94557, 94647, 94745, 94820, 94891, 94949, 95020, 95105, 95256, 95327, 95388, 95446, 95507, 95587, 95640]
```

2026-11-18 93,665 → 2026-12-17 95,640（+1,975）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `8e4cd28a83a1` · [字段定义](../../DATASET.md)*
