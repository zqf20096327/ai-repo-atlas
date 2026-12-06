# nyldn/claude-octopus

⭐ 4,541 · Shell · MIT · 推送 2026-12-05 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**让多模型对同一任务给出意见并标记分歧的开发者插件**

以 Claude Code 插件形式运行的多模型编排层：在保留 Claude Code 内置工作流之外，接入最多 12 个外部 provider（Codex、Copilot、Ollama、Qwen 等），通过 /octo:* 显式调用发起多模型评审、辩论与研究，75% 共识门标记分歧。包含 31 个角色 persona、56 个命令、64 个技能，支持跨会话记忆集成与 Dark Factory 自动流水线。默认休眠，不改变普通请求路由。需要 Claude Code v2.1.14+，支持 Linux/macOS 原生与 Windows WSL。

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

- 75% 共识门在交付前标记多模型分歧
- 12 个外部 provider 集成，零外部 provider 也可启动
- 31 persona / 56 命令 / 64 技能的显式工作流体系
- 同时支持 Claude Code、Codex、Cursor (MCP)、OpenCode 等宿主

## 适用场景

- 代码交付前让多个模型对抗式评审找出盲点
- 按 Discover→Define→Develop→Deliver 流程跑规格驱动开发
- 用本地 Ollama 零成本参与多模型共识

## 场景标签

`代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity C
> L17: 🐙 **Research, build, review, and ship — with twelve external providers checking the host's work.** Claude-native ha
> L145: Cursor uses Octopus as an **MCP server** (not a plugin — Cursor doesn't have Claude Code's plugin system). You get

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 4276 --> 4566
    line [4300, 4413, 4429, 4433, 4436, 4441, 4442, 4445, 4452, 4464, 4471, 4473, 4482, 4484, 4485, 4492, 4502, 4506, 4512, 4517, 4521, 4522, 4526, 4533, 4542, 4541]
```

2026-11-06 4,300 → 2026-12-06 4,541（+241）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `648dba70469c` · [字段定义](../../DATASET.md)*
