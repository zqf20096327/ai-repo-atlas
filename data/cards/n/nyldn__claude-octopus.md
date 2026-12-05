# nyldn/claude-octopus

⭐ 4,542 · Shell · MIT · 推送 2026-12-04 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**为 Claude Code 开发者提供多模型对比审查的插件**

以 Claude Code 插件形式运行的多模型编排工具：内置 12 个外部提供方接入（Codex、Copilot、Ollama、OpenRouter 等），同一任务可让多个模型给出意见，通过 75% 共识门控在交付前标出分歧。包含 31 个角色 persona、56 个命令、64 个技能；默认休眠，仅显式 /octo:* 触发。支持 Codex CLI、Cursor（MCP）、OpenCode、Factory Droid 等宿主安装，要求 Claude Code v2.1.14+，支持 Linux/macOS 及 Windows WSL。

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

- 接入 12 个外部提供方，多模型对同一任务给出意见并标注分歧
- 75% 共识门控在生产前标记不一致结论
- 31 个 persona、56 个命令、64 个可复用技能
- 默认休眠，仅显式 /octo:* 命令激活

## 适用场景

- 发布前用多个模型交叉审查代码
- 让不同模型对同一设计或研究任务给出意见并查看分歧
- 在 Claude Code 中按 Dark Factory 模式从 spec 自动运行完整流水线

## 场景标签

`代码审查` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity C
> L17: 🐙 **Research, build, review, and ship — with twelve external providers checking the host's work.** Claude-native ha
> L44: That's it. Setup detects installed providers, shows what's missing, and walks you through configuration. You need *

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 4276 --> 4566
    line [4350, 4300, 4413, 4429, 4433, 4436, 4441, 4442, 4445, 4452, 4464, 4471, 4473, 4482, 4484, 4485, 4492, 4502, 4506, 4512, 4517, 4521, 4522, 4526, 4533, 4542]
```

2026-11-02 4,350 → 2026-12-05 4,542（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ea2512b30e05` · [字段定义](../../DATASET.md)*
