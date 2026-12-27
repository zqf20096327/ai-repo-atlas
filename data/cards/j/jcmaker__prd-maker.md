# jcmaker/prd-maker

⭐ 18 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jcmaker/prd-maker) · 个人维护 · 中文 README

**通过访谈生成 AI 编码代理可执行 PRD.md 的 Claude Code/Codex 插件**

以 Claude Code / Codex 插件形式分发的一套 agent skill：通过自适应访谈（最多 10 问、单问单条、可多选）从用户想法中抽取 8 个必备要素，生成单一 PRD.md。针对 agent 执行特性强制三项结构原则：显式 non-goals、机器可验证验收标准、分阶段范围；文件顶部附 agent 指令头并要求实施中写 ADR 决策记录。附带纯 Python 标准库的结构 linter（6 项确定性检查）与 /prd-to-html 确定性转换脚本。无外部依赖，输出纯 markdown。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自适应访谈按技术水平分开发者/非开发者两条提问路径
- 生成含 agent 指令头与 ADR 机制的单文件 PRD.md
- Python 标准库 linter 做六项确定性结构检查
- 遵循开放 Agent Skills 标准，可用于 Codex/Cursor 等其他 agent

## 适用场景

- 非开发者通过回答问题得到可供 AI 编码代理执行的 PRD
- 开发者为 agent 项目补充 non-goals 与可验证验收标准
- 把现有 PRD 转成便于人类阅读的离线 HTML 报告

## 场景标签

 · 领域:开发者工具/AI 编码工作流

## 证据(README 行号)

> L13: **Say your idea out loud, get a `PRD.md` any AI coding agent can execute — a plugin for Claude Code · Codex.**
> L54: The internals follow **progressive disclosure**. A thin orchestrator (`SKILL.md`, 45 lines) runs the flow and pulls
> L226: The skill content (`SKILL.md` + `references/` + `scripts/`) follows the tool-agnostic **open Agent Skills standard

## 星数曲线

```mermaid
xychart-beta
    title "jcmaker/prd-maker 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-22", "2026-12-27"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-28 17 → 2026-12-27 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a807c70fd30e` · [字段定义](../../DATASET.md)*
