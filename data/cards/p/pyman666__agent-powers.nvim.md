# pyman666/agent-powers.nvim

⭐ 4 · Lua · MIT · 推送 2026-12-26 · [GitHub](https://github.com/pyman666/agent-powers.nvim) · 个人维护 · 中文 README

**Neovim 的规格驱动、审计为中心的 AI Agent 工作流插件**

基于 agent-buffer.nvim 的 Neovim 0.13+ 插件，提供规格驱动开发（SDD）与全新上下文审计的工作流管理：内置 sdd（spec→implement→audit）与 audit（audit→fix→reaudit）两类流程，支持声明式自定义线性工作流。每轮审计启动零历史、绑定 Git 快照的独立只读 Agent 会话，阶段以 Markdown 文件记录并设人工审批门，附带三个内置方法论技能与同步命令。要求已安装 agent-buffer.nvim 作为运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- sdd 默认工作流：spec→implement→audit 及可重复的收敛循环
- Fresh-Context Audit：每轮启动零历史独立会话并绑定代码快照 SHA
- 阶段读写纯 Markdown 文件，人工持最终审批权
- 声明式自定义线性工作流与内置技能同步（:AgentPowersSyncSkills）

## 适用场景

- 在 Neovim 中让 CLI Agent 按规格先行的流程开发功能
- 对已有代码或 diff 做多轮独立审计并跟进修复
- 为团队自定义阶段化 Agent 工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A lightweight, **Spec-Driven, Audit-Centered** Agent workflow toolkit for Neovim **0.13+**, built on top of
> L24: - **100% Runtime reuse** — All CLI Agent processes, Terminal Buffers, and RPC messaging stay in `agent-buffer.nvim`


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ef04adb08eb7` · [字段定义](../../DATASET.md)*
