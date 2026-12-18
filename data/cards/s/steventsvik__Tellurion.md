# steventsvik/Tellurion

⭐ 151 · Zig · MIT · 推送 2026-12-17 · [GitHub](https://github.com/steventsvik/Tellurion) · [官网](https://steventsvik.github.io/Tellurion/) · 个人维护

**macOS 终端：集中监控与操控多个 AI 编码 agent**

基于 Ghostty 的 macOS 终端分支（非官方 fork，遵循 MIT），面向同时运行多个 AI 编码 agent 的开发者。它实时显示每个 agent 正在读写的文件、在项目中的位置与状态；提供侧边栏、Mission Control、跟随 agent 编辑的代码编辑器、逐回合快照撤销、手机端远程审批、review 收件箱、Orchestrator 编排、本地模型聊天等功能。要求 Apple silicon 与 macOS 13+，通过 curl 安装脚本分发，Ghostty 原有配置可直接沿用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个 agent 实时状态上报（Claude Code、Codex、Gemini CLI、Copilot CLI 等），另有八个被识别名称与标志
- 每回合项目快照，一键撤销该回合的更改
- Orchestrator 由一个 lead agent 分派与回收项目任务，支持先出计划再执行、崩溃后继续
- 本地模型聊天与 Model lab：在 Mac 上用自有样本训练开源模型

## 适用场景

- 同时跑多个 agent 处理多个项目，在一个界面监控与审批
- 在手机上查看终端并回答 agent 的权限请求
- 让多个 agent 做同一任务并保留最好结果
- 用预算上限与冲突雷达控制多 agent 并行改动

## 场景标签

`多智能体` `编码 Agent` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L36: **Tellurion is a macOS terminal for developers who run several AI coding agents,
> L38: Ghostty, the fast native terminal, that shows what every agent is
> L44: Everything Ghostty does still works, and your Ghostty config works as-is. This fork tracks

## 星数曲线

```mermaid
xychart-beta
    title "steventsvik/Tellurion 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-26", "2026-12-10", "2026-12-18"]
    y-axis "stars" 140 --> 152
    line [141, 143, 144, 151, 151]
```

2026-11-19 141 → 2026-12-18 151（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a50a8a46172d` · [字段定义](../../DATASET.md)*
