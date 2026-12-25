# MasihMoafi/Elpis

⭐ 55 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/MasihMoafi/Elpis) · [官网](https://elpis.masihmoafi.com/) · 个人维护

**给 Linux 开发者的多 agent 编排工具，管理编码代理的上下文**

基于 OpenAI Codex（fork）的 AI 编码代理 harness，提供 Electron 桌面应用与 Rust 终端两种形态，共享同一引擎与状态目录。核心机制：Context Ledger 逐项列出并控制 agent 看到的指令文件/文件/记忆及其 token 成本；Smart Prune 在工具输出进入历史前缩短；Workflows 用 Kahn 图按波次编排多 agent（Sequential/Parallel/Recursive/Voting），每个 agent 独占文件夹并由 checker 与 Mother agent 审核后合并。仅支持 Linux x86_64，无 macOS/Windows 构建，Smart Prune 等标记为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Context Ledger 显示每项上下文的 token 成本并可逐项增删
- 多 agent 工作流按 Kahn 算法分波执行，写者隔离于 worktree
- Smart Prune 在 admission 前缩短工具输出并写入 fsync 审计
- 桌面与终端应用共享一套引擎与会话状态

## 适用场景

- 控制编码 agent 的上下文窗口，排除无关指令文件
- 让多个 agent 分工完成一个编码任务并互相检查
- 在桌面或终端查看每次请求的 token、工具调用与缓存命中时间线

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Elpis is an open-source AI coding agent harness for Linux built on OpenAI Codex. Run a team in the Electron desktop
> L63: Elpis keeps Codex's Rust engine, its tools and its sandbox, and adds its controls around the chosen model:
> L84: The desktop app is Electron with a Node bridge, which drives each agent over the Agent Client Protocol. No model we

## 星数曲线

```mermaid
xychart-beta
    title "MasihMoafi/Elpis 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-23", "2026-12-25"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-11-26 54 → 2026-12-25 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5b4b109f68be` · [字段定义](../../DATASET.md)*
