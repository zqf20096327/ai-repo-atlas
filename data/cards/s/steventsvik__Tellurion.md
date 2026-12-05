# steventsvik/Tellurion

⭐ 144 · Zig · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/steventsvik/Tellurion) · [官网](https://steventsvik.github.io/Tellurion/) · 个人维护

**面向多 AI 编码 agent 的 macOS 终端监控与编排**

基于 Ghostty 的 macOS 终端分支（AGPL-3.0，Apple silicon、macOS 13+），供同时运行多个 AI 编码 agent（Claude Code、Codex、Gemini CLI 等）的开发者使用。实时展示每个 agent 的读取、编辑、等待状态与工具调用时间线；提供逐回合快照撤销、审批通知可从手机应答、project memory 共享、agent 间交接、Orchestrator 编排、任务列表夜班执行、按 agent 预算上限，以及通过 Ollama 在本机离线对话本地模型。为非官方分支，跟踪 Ghostty 官方发布。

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

- 实时呈现 9 个 agent 的工作状态、diff 与工具调用时间线
- 逐回合快照撤销与 review inbox
- Orchestrator 由 Claude Code 或 Codex 作 lead agent 分派任务，可在退出后恢复
- 通过 Ollama 在 Mac 本机离线对话模型，另提供 Mac 上的模型训练（Model lab）

## 适用场景

- 同时管理跨多个项目的多个编码 agent
- 从手机审批 agent 的权限请求
- 让多个 agent 跑同一任务并保留最佳结果
- 在无网络环境下与本机模型对话

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L35: **Tellurion is a macOS terminal for developers who run several AI coding agents,
> L37: Ghostty, the fast native terminal, that shows what every agent is
> L43: Everything Ghostty does still works, and your Ghostty config works as-is. This fork tracks

## 星数曲线

```mermaid
xychart-beta
    title "steventsvik/Tellurion 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-22", "2026-11-26", "2026-12-05"]
    y-axis "stars" 116 --> 146
    line [136, 118, 141, 143, 144, 144]
```

2026-11-02 136 → 2026-12-05 144（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `f93fd158ddf0` · [字段定义](../../DATASET.md)*
