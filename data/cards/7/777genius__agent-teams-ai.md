# 777genius/agent-teams-ai

⭐ 2,675 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/777genius/agent-teams-ai) · [官网](https://agentteams.live) · 个人维护

**把 AI agent 编成团队协作的开源桌面工作台**

开源桌面应用（macOS/Windows/Linux），用户以自然语言下达目标，创建最多 30 个 agent 的团队并分配角色与通信规则。核心机制：通过自动检测已装的 Claude Code/Codex/OpenCode 运行时或从 UI 连接 Cursor、GitHub Copilot 等服务来执行 agent；提供跨团队任务移交的实时图、看板、执行日志、token 用量与预算分析、定时调度，以及审批式工具执行控制。数据本地管理，无云后端存储代码。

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

- 每个 agent 可独立选择运行时与模型，支持 300+ 模型、200+ 提供商
- 本地/自托管模型：Ollama、LM Studio、llama.cpp 及 OpenAI 兼容端点
- 跨团队移交图、看板与任务级执行日志
- token 用量/预算分析与定时（cron）调度

## 适用场景

- 把编码任务拆给多个 agent 团队并跟踪移交与阻塞
- 混合使用已有订阅、API key 和本地模型组建团队
- 为团队设置 token 预算并查看用量分析
- 用定时任务让 agent 团队按计划自动运行

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Free, open-source desktop app for macOS, Windows and Linux. For coding and broader project work. 300+ models · 200
> L123: Agent Teams AI is a free, open-source workspace for building and running AI teams across Codex, Claude Code, OpenC
> L141: - **Multi-provider orchestration** — choose a runtime and model for each teammate. Auto-detect installed Claude Co

## 星数曲线

```mermaid
xychart-beta
    title "777genius/agent-teams-ai 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2503 --> 2690
    line [2518, 2523, 2529, 2537, 2557, 2567, 2574, 2581, 2583, 2592, 2598, 2608, 2614, 2615, 2616, 2620, 2624, 2631, 2637, 2644, 2655, 2661, 2664, 2669, 2671, 2675]
```

2026-11-21 2,518 → 2026-12-20 2,675（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `46191c9b8003` · [字段定义](../../DATASET.md)*
