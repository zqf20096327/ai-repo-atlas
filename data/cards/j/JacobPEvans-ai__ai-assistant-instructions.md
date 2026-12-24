# JacobPEvans-ai/ai-assistant-instructions

⭐ 10 · Shell · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/JacobPEvans-ai/ai-assistant-instructions) · 个人维护

**跨 AI 编码助手的统一指令与工作流配置框架**

为 AI 编码助手提供集中式指令、规则与工作流配置的仓库：维护 AGENTS.md/CLAUDE.md/GEMINI.md 规范配置、自动加载规则（agentsmd/rules/）与默认开发工作流，并附带 CI 校验工具。AI 助手在会话启动时自动读取这些配置。本仓库只含配置本身，斜杠命令与技能以单独的 Claude Code 插件市场交付。支持 Claude、GitHub Copilot、Gemini 三种助手的集成方式，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 Claude/Copilot/Gemini 的统一 AI 助手配置（AGENTS.md/CLAUDE.md/GEMINI.md）
- 自动加载规则与默认自主开发循环（研究-规划-验证-收尾）
- 通过符号链接实现单一来源的 DRY 配置，含跨会话记忆库机制
- 附带 CI 校验工具保持配置一致性

## 适用场景

- 在多个项目中复用统一的 AI 编码助手指令
- 让团队在 Claude、Copilot、Gemini 间保持一致的开发工作流
- 维护跨会话的 AI 上下文记忆库

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: A centralized collection of instructions, workflows, and configurations for AI coding assistants.
> L54: Once installed, the AI assistants read `CLAUDE.md` / `AGENTS.md` / `GEMINI.md`
> L71: ## Supported AI Assistants

## 星数曲线

```mermaid
xychart-beta
    title "JacobPEvans-ai/ai-assistant-instructions 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `1f71780d1780` · [字段定义](../../DATASET.md)*
