# martinholovsky/SOTA-skills

⭐ 35 · Python · CC-BY-4.0 · 推送 2026-12-23 · [GitHub](https://github.com/martinholovsky/SOTA-skills) · [官网](https://probably.group) · 个人维护

**为 AI 编码助手提供 43 条工程最佳实践规则的技能库**

面向 Claude Code、Codex、Gemini CLI 等 AI 编码助手的工程规则库，含 43 个技能（352 个文件），覆盖安全、架构、API、数据库、测试与运维及 10 种语言。通过 sota 路由器按任务加载匹配的规则文件，每轮对话重申路由指令，支持 BUILD 与 AUDIT 两种模式。以 Claude Code 插件或 clone 后运行安装脚本两种方式安装，内容许可 CC BY 4.0，代码许可 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 43 个技能按任务自动路由，仅加载所需规则文件
- BUILD 与 AUDIT 双模式，可构建新代码或审计现有代码
- 每轮提示重申路由指令，规则可在长会话中保持生效
- 除 Claude Code 外可安装到 Codex、Copilot、Cursor、Gemini CLI

## 适用场景

- 让 AI 编码助手在写代码时遵循安全与测试等工程规范
- 对已有代码库按条目做完整审计并生成修复建议
- 非托管/夜间无人值守的自动化会话中保持规则约束

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Make your AI coding assistant build and audit like your most senior engineer.** SOTA-skills is
> L16: How it works: a plain prompt is routed automatically — the sota router maps the task to skills, only the matching r
> L30:  Native on Claude Code; other agents get the skills but not the per-turn reminder, and no lift

## 星数曲线

```mermaid
xychart-beta
    title "martinholovsky/SOTA-skills 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 28 --> 36
    line [29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-25 29 → 2026-12-24 35（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1d8efc4a1497` · [字段定义](../../DATASET.md)*
