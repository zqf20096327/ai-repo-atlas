# OpenHands/OpenHands

⭐ 95,105 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**自托管的编码 Agent 控制中心：统一运行多种 Agent 与自动化**

面向开发者的自托管控制中心，将编码 Agent 组成常驻工程团队。默认内置运行开源 OpenHands agent，同时支持接入 Claude Code、Codex、Gemini CLI、Pi、OpenCode 及任何 ACP 兼容 agent；后端可在本地、Docker、VM 或云端之间切换，并支持按计划或 webhook 触发自动化，集成 Slack、GitHub、Notion、Linear 等服务。提供 npm 全局安装、Docker 容器与源码三种安装路径，无沙箱模式会授予 agent 完整文件系统访问权限。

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

- 默认运行开源 OpenHands agent，支持 Claude Code、Codex、Gemini CLI 等 ACP 兼容 agent
- 本地、Docker、VM、云多后端切换，多 Docker 沙箱隔离并发会话
- 自动化工作流按计划或 webhook 触发，集成 Slack/GitHub/Notion/Linear
- REST API 架构的 Agent Server，可单机运行多个 agent

## 适用场景

- 将 GitHub issue 自动分解为任务
- 生成报告并发布到 Slack
- 搭建共享的代码审查与依赖更新 Agent 服务
- 在本地或服务器上自托管管理多个编码 agent

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L24: OpenHands Agent Canvas turns your coding agents into a self-hosted, always-on engineering team. It's a developer co
> L28: Agent Canvas runs the open source OpenHands agent out-of-the-box, but can use third-party agents such as Claude Cod

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 92756 --> 95225
    line [92961, 93144, 93247, 93341, 93421, 93467, 93523, 93606, 93665, 93759, 93846, 93922, 93962, 94075, 94165, 94336, 94414, 94461, 94498, 94557, 94647, 94745, 94820, 94891, 94949, 95020, 95020]
```

2026-11-08 92,961 → 2026-12-08 95,020（+2,059）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `805b212e5acf` · [字段定义](../../DATASET.md)*
