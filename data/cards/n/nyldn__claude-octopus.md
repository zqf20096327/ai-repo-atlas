# nyldn/claude-octopus

⭐ 4,570 · Shell · MIT · 推送 2026-12-14 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**面向 Claude Code 的多模型编排插件：让多个 AI 对同一任务给出意见并标记分歧**

以 Claude Code 插件（另支持 Codex 插件、Cursor 的 MCP server、OpenCode 等宿主）形式安装的多模型编排层：默认休眠，仅在用户显式调用 /octo:* 时激活，将研究、设计或编码任务分发给最多十二个外部模型服务商，并以 75% 共识门标记模型间分歧。提供 31 个角色 persona、56 个命令、64 个技能模块，支持跨会话持久记忆与 Dark Factory 自动流水线。零外部服务商即可起步；Linux/macOS 原生运行，Windows 需 WSL 或 SSH。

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
- 31 persona / 56 命令 / 64 技能模块，显式工作流按需选择专家
- 支持 Claude Code、Codex、Cursor(MCP)、OpenCode、Factory Droid 等宿主
- 集成 claude-mem 等实现跨会话持久记忆

## 适用场景

- 代码交付前让多个模型做对抗性评审并暴露分歧点
- 对架构或调试问题获取多模型意见
- 按 Dark Factory 模式从规格说明自动跑完整交付流水线

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity C
> L5: **Claude-native first, Octopus for escalation.** Use Claude-native `/init`, `/review`, and `/security-review` when C

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 24 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15"]
    y-axis "stars" 4441 --> 4581
    line [4452, 4464, 4471, 4473, 4482, 4484, 4485, 4492, 4502, 4506, 4512, 4517, 4521, 4522, 4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564, 4567, 4570]
```

2026-11-16 4,452 → 2026-12-15 4,570（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `96a6d55ee58f` · [字段定义](../../DATASET.md)*
