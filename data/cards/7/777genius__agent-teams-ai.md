# 777genius/agent-teams-ai

⭐ 2,616 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/777genius/agent-teams-ai) · [官网](https://agentteams.live) · 组织维护

**把 AI agent 编成团队协作的开源桌面编排工作台**

面向 macOS/Windows/Linux 的免费开源桌面应用（Electron 打包，提供 dmg/exe/AppImage/deb/rpm/pacman 安装包），用于把多个 AI agent 组建为团队：可创建最多 30 个成员的团队、分配角色与沟通规则、跨团队委派与交接，配合看板、实时任务图、执行日志、内置终端、token 用量与预算分析等功能。模型侧通过接入 Claude Code、Codex、OpenCode 等运行时及多家 provider 实现，宣称覆盖 300+ 模型、200+ provider，并提供无鉴权的免费模型入口；支持 Ollama 等 OpenAI 兼容本地端点。数据本地管理，无自建云后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 最多 30 个 agent 的团队组建、角色分配与跨团队协调
- 自动检测已装的 Claude Code/Codex/OpenCode 运行时，支持 Ollama/LM Studio/llama.cpp 等 OpenAI 兼容端点
- token 用量、成本估算与按团队/项目的预算告警
- 看板、实时任务图、任务级日志与定时（cron）自动化

## 适用场景

- 用自然语言给团队下达目标，让多个编码 agent 分工完成开发任务
- 同时接入订阅账号、API key 与本地模型来编排 agent 团队
- 跟踪多团队/多项目的 token 消耗并设置预算上限

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Free, open-source desktop app for macOS, Windows and Linux. For coding and broader project work. 300+ models · 200
> L122: Agent Teams AI is a free, open-source workspace for building and running AI teams across Codex, Claude Code, OpenC
> L140: - **Multi-provider orchestration** — choose a runtime and model for each teammate. Auto-detect installed Claude Co

## 星数曲线

```mermaid
xychart-beta
    title "777genius/agent-teams-ai 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2279 --> 2646
    line [2309, 2447, 2457, 2462, 2472, 2477, 2489, 2494, 2498, 2504, 2509, 2513, 2518, 2523, 2529, 2537, 2557, 2567, 2574, 2581, 2583, 2592, 2598, 2608, 2614, 2615, 2616]
```

2026-11-07 2,309 → 2026-12-07 2,616（+307）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `2a24c0ee04e6` · [字段定义](../../DATASET.md)*
