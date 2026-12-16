# nyldn/claude-octopus

⭐ 4,578 · Shell · MIT · 推送 2026-12-15 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**为 Claude Code 等宿主引入多模型共识审查的插件**

以 Claude Code 插件（另支持 Codex、Cursor MCP、OpenCode 等）形式安装的多模型协作框架：在保留内置 Claude Code 原生命令的同时，提供 /octo:* 命令将研究、审查、开发任务分发给最多 12 个外部模型服务商，并用 75% 共识门标记分歧。含 31 个角色化 persona、56 个命令、64 个技能模块，集成 claude-mem 等实现跨会话记忆。默认休眠，仅显式 /octo:* 触发；需 Claude Code v2.1.346+，Windows 经 WSL 或 SSH 使用。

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

- 12 个外部服务商集成，75% 共识门在交付前标记模型分歧
- 31 个角色化 persona、56 个斜杠命令、64 个技能模块
- 默认休眠、显式调用，可选自动路由需环境变量 opt-in
- 跨 Claude Code/Codex/Cursor/OpenCode/Factory Droid 等宿主安装

## 适用场景

- 发布前让多个模型交叉审查代码与设计决策
- 在 Claude Code 中以斜杠命令运行多模型对抗式评审
- 用 Dark Factory 模式从规格说明自动跑完整开发流水线

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity C
> L17: 🐙 **Research, build, review, and ship — with twelve external providers checking the host's work.** Claude-native ha
> L55: Code's native manual-invocation gate. Start it with `/octo:*`.

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 4440 --> 4590
    line [4452, 4464, 4471, 4473, 4482, 4484, 4485, 4492, 4502, 4506, 4512, 4517, 4521, 4522, 4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564, 4567, 4570, 4578]
```

2026-11-17 4,452 → 2026-12-16 4,578（+126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `80b96fbe6984` · [字段定义](../../DATASET.md)*
