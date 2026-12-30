# 777genius/agent-teams-ai

⭐ 2,766 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/777genius/agent-teams-ai) · [官网](https://agentteams.live) · 个人维护

**把 AI agents 编组为团队协作的多 agent 编排桌面应用**

Electron 桌面应用（macOS/Windows/Linux），用户设定目标后组建最多 30 个 agent 的团队，为每个成员分配角色、运行时与模型，定义沟通规则，由 lead 汇报并交付结果。功能覆盖 Kanban 任务板、实时消息图、执行日志、内置终端、token 用量与预算分析、定时自动化、团队模板与跨团队通信。可自动检测已装的 Claude Code/Codex/OpenCode 运行时，或连接 Cursor、GitHub Copilot 等服务，也支持 Ollama、LM Studio、llama.cpp 等本地端点；提供免登录免费模型入门。数据本地管理，无云端后端存储代码。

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

- 单团队最多 30 个 agent，支持角色分配与跨团队消息传递
- 每个成员可选运行时与模型：自动检测 Claude Code/Codex/OpenCode，或接本地 Ollama/llama.cpp
- token 用量分析、月度预算与告警阈值、成本估算
- 定时自动化（含 cron）与逐条工具审批的自治度控制

## 适用场景

- 让工程与 QA 两个 agent 团队协作完成一个功能并互相验证
- 在一个界面里管理多个编码 agent 的订阅账号与 token 开销
- 用 cron 定时让 agent 团队执行周期性任务
- 通过团队模板复用销售/支持/运营等非编码场景的角色配置

## 场景标签

`多智能体` `编码 Agent` `推理引擎` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L138: Agent Teams AI is a free, open-source workspace for building and running AI teams across Codex, Claude Code, OpenC
> L156: - **Multi-provider orchestration** — choose a runtime and model for each teammate. Auto-detect installed Claude Co

## 星数曲线

```mermaid
xychart-beta
    title "777genius/agent-teams-ai 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2565 --> 2784
    line [2583, 2592, 2598, 2608, 2614, 2615, 2616, 2620, 2624, 2631, 2637, 2644, 2655, 2661, 2664, 2669, 2671, 2675, 2680, 2681, 2686, 2688, 2693, 2711, 2766]
```

2026-12-01 2,583 → 2026-12-30 2,766（+183）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0d41a6b48635` · [字段定义](../../DATASET.md)*
