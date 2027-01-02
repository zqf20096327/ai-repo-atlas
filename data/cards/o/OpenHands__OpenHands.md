# OpenHands/OpenHands

⭐ 96,837 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**自托管 coding agent 控制中心：统一运行多个智能体与自动化**

Agent Canvas 是一个自托管的开发者控制中心，用于启动和管理编码智能体对话与自动化任务。默认运行开源 OpenHands agent，也可接入 Claude Code、Codex、Gemini CLI、Pi、OpenCode 等任何 ACP 兼容 agent，并在本地、Docker、VM、云等多类后端间切换。提供自动化编排（定时/webhook 触发），可与 Slack、GitHub、Linear、Notion 等第三方服务集成；LLM 可自选任意模型。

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

- 支持 OpenHands、Claude Code、Codex、Gemini、Pi、OpenCode 及任意 ACP 兼容 agent
- 后端可切换：本地、Docker 容器、VM、企业基础设施或 OpenHands Cloud
- 自动化工作流：定时或 webhook 触发，集成 Slack/GitHub/Linear/Notion
- 四种安装方式：npm 全局包、Docker 沙箱、多容器隔离、源码运行

## 适用场景

- 把 GitHub issue 自动分解为任务并生成报告推送到 Slack
- 团队共享一个 Agent Server 做代码审查和依赖更新
- 在多台后端机器间统一管理和切换编码 agent 会话

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L24: OpenHands Agent Canvas turns your coding agents into a self-hosted, always-on engineering team. It's a developer co
> L197: Agent Canvas is powered by the OpenHands Agent Server, a REST API for running multiple agents on a single machine.

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 94624 --> 96981
    line [94820, 94891, 94949, 95020, 95105, 95256, 95327, 95388, 95446, 95507, 95587, 95640, 95775, 95833, 95884, 95941, 96040, 96134, 96196, 96286, 96371, 96424, 96498, 96664, 96723, 96785, 96785]
```

2026-12-04 94,820 → 2027-01-02 96,785（+1,965）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3136bbbdd345` · [字段定义](../../DATASET.md)*
