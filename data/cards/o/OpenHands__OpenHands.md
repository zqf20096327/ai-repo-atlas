# OpenHands/OpenHands

⭐ 95,884 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**自托管的编码 agent 控制中心：统一运行多种 agent 与自动化**

Agent Canvas 是一个自托管的前端控制中心，用于启动编码 agent 的会话与自动化任务（如生成发布到 Slack 的报告、将 GitHub issue 分解为任务）。底层由 OpenHands Agent Server（REST API）驱动，支持在本地、Docker 容器、虚拟机、云端等多种后端运行 agent，可在前端切换后端；内置自动化服务可按计划或 webhook 触发。默认运行开源 OpenHands agent，也可接入 Claude Code、Codex、Gemini CLI、Pi、OpenCode 等任何 ACP 兼容 agent。LLM 可自选。提供 Docker 镜像与 npm 安装两种方式，另有 OpenHands Cloud 商业托管服务。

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

- 自托管运行时支持本地、Docker、VM、云等多种 agent 后端并可切换
- 支持 OpenHands、Claude Code、Codex、Gemini CLI、Pi、OpenCode 及任意 ACP 兼容 agent
- 自动化工作流按计划或 webhook 触发，集成 Slack、GitHub、Linear 等
- 多 Docker 沙箱模式下每个会话在独立容器中并发运行

## 适用场景

- 在自托管环境统一管理团队共享的代码审查与依赖更新 agent
- 配置定时/webhook 触发的自动化（如 issue 分解、报告推送 Slack）
- 在笔记本电脑上本地运行编码 agent 并按需切换远端后端

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L197: Agent Canvas is powered by the OpenHands Agent Server, a REST API for running multiple agents on a single machine.

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 93726 --> 96080
    line [93922, 93962, 94075, 94165, 94336, 94414, 94461, 94498, 94557, 94647, 94745, 94820, 94891, 94949, 95020, 95105, 95256, 95327, 95388, 95446, 95507, 95587, 95640, 95775, 95833, 95884]
```

2026-11-21 93,922 → 2026-12-20 95,884（+1,962）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0dee81600f16` · [字段定义](../../DATASET.md)*
