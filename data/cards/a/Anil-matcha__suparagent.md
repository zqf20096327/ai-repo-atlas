# Anil-matcha/suparagent

⭐ 7,429 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Anil-matcha/suparagent) · [官网](https://suparagent.ai) · 个人维护

**自托管的 AI 同事工作区：命名 agent、记忆与审批**

一个用于运行 AI 同事的工作区应用：用户创建命名 agent，为其分配角色、工作区、记忆与审批模式，支持团队 lead 将任务委托给专家 agent、定时/ webhook 触发的 routine、任务板与日历、可录制的操作回放（实验性）以及手机端配对控制。桌面版从源码运行，也可自托管服务器；不含模型，需自备引擎（Claude Code、Codex CLI、Gemini CLI、OpenRouter、Ollama 等）与 provider 账户。项目处于早期，安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 命名 agent 配独立工作区、记忆、routine 与审批模式（Ask first 等）
- lead agent 可将任务拆分并委托给专家 agent 协作
- 支持 Claude Code/Codex/Gemini CLI/ACP/OpenRouter/Ollama 等多种引擎
- Today 视图汇总待审批、routine 结果与引擎失败

## 适用场景

- 组建 researcher+editor 类 agent 团队协作产出项目简报
- 为重复任务设置定时 routine 并逐次审批结果
- 自托管服务器让 agent 与 routine 持续可用

## 场景标签

`AI 助手` `GUI 自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A workspace for AI coworkers.**
> L10: Bring your own engine and provider account. Suparagent does not include a model
> L140: Connect an engine you already use: Claude Code or Codex CLI, Gemini CLI,

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/suparagent 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 7161 --> 7446
    line [7184, 7204, 7215, 7231, 7244, 7256, 7262, 7267, 7270, 7275, 7288, 7294, 7298, 7304, 7313, 7325, 7333, 7356, 7362, 7368, 7382, 7389, 7399, 7402, 7411, 7416, 7423]
```

2026-11-28 7,184 → 2026-12-27 7,423（+239）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2b90db1a86fa` · [字段定义](../../DATASET.md)*
