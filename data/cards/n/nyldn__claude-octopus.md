# nyldn/claude-octopus

⭐ 4,522 · Shell · MIT · 推送 2026-12-01 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**多模型交叉审查的 Claude Code 插件：出货前暴露模型分歧**

以 Claude Code 插件形式安装的多模型编排工具，可在 Codex CLI、Cursor（经 MCP）、OpenCode、Factory Droid 等宿主中运行。接入最多 12 个外部模型提供方，对研究、设计、编码任务并行获取多模型意见，以 75% 共识门标记分歧。内置 31 个角色化 persona、56 个斜杠命令、64 个技能模块；默认休眠，仅经显式 /octo:* 调用。零外部提供方即可启动，仅支持 Linux/macOS，Windows 需 WSL 或 SSH。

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

- 最多 12 个外部提供方集成，75% 共识门标记多模型分歧
- 31 个 persona、56 个命令、64 个技能模块，按工作流显式选用
- Dark Factory 模式从规格自主运行研究到交付全流程
- 集成 claude-mem/agentmemory/deja-vu 实现跨会话记忆

## 适用场景

- 出货前让多个模型交叉审查代码与设计并暴露分歧
- 在 Claude Code/Codex/Cursor 中运行多 LLM 对抗式评审
- 按任务选择架构、调试、TDD 等专项工作流

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity C
> L25: 🐙 **31 specialized personas** (role-specific AI agents like security-auditor, backend-architect), **56 commands** (

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 4278 --> 4544
    line [4330, 4336, 4346, 4350, 4300, 4413, 4429, 4433, 4436, 4441, 4442, 4445, 4452, 4464, 4471, 4473, 4482, 4484, 4485, 4492, 4502, 4506, 4512, 4517, 4521, 4522]
```

2026-10-30 4,330 → 2026-12-02 4,522（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `1d165f79b5a8` · [字段定义](../../DATASET.md)*
