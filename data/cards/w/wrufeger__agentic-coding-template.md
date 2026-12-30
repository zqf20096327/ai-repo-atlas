# wrufeger/agentic-coding-template

⭐ 12 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/wrufeger/agentic-coding-template) · [官网](https://wrufeger.github.io/agentic-coding-template-docs/) · 个人维护

**为 AI 编码助手提供规则、技能、子代理与钩子的项目模板**

一个项目模板，将 AI 编码助手转化为遵循流程的协作者：内置二十多个技能（想法转任务、先写失败测试的 bug 修复、重构、发布、PR 等）与九个子代理角色，通过 hooks 在 Claude Code 中强制执行机械性规则（禁止写入 .act/、提交前扫描密钥、脏树禁止硬重置）。工作状态以日志、任务、决策形式存于 docs/ai/ 并随代码版本化。需要 Python 3.9+（仅标准库）。一次性脚本场景成本高于收益；规则加载约占 8,000–9,000 tokens。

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

- 二十多个 SKILL.md 格式技能与九个子代理角色，各角色有独立模型与力度层级
- Claude Code hooks 强制执行检查：密钥扫描、写入范围限制、脏树保护
- act-update 以 diff+确认方式更新模板，act-doctor 检查漂移
- 支持 Claude Code、GitHub Copilot、Codex、Grok Build、Gemini CLI 及任意可读 Markdown 的助手

## 适用场景

- 为跨多个会话的长期项目建立 AI 协作的流程与规则
- 接手已有代码库，让助手按测试先行、文档同步的流程修改
- 在团队内统一 AI 编码的质量检查与交接方式

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Turns your AI coding assistant into a reliable member of the team — in a new project or one that
> L118: - **`.act/`** — the template layer: rules, coding rule sets, skills, sub-agent roles, hooks, and
> L132: - **Claude Code** gets everything: rules by import, skills by name, sub-agent roles with a model and

## 星数曲线

```mermaid
xychart-beta
    title "wrufeger/agentic-coding-template 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-19", "2026-12-30"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-01 10 → 2026-12-30 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `624dfe46cda5` · [字段定义](../../DATASET.md)*
