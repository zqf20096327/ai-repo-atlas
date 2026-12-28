# Rezkymaulanaidh/rezky-agent-skill

⭐ 5 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Rezkymaulanaidh/rezky-agent-skill) · [官网](https://rezkymaulanaidh.github.io/rezky-agent-skill/) · 个人维护 · 中文 README

**给 AI agent 产出的论文/幻灯/代码等交付物加质检门禁的技能**

以 Agent Skills 布局（SKILL.md + references/）分发的技能，装入 Claude Code、OpenCode、Codex、Cursor 等编码 agent 运行时，对其生成的论文、幻灯、表格、代码与分析类交付物执行证据核验与评分。机制包括四个努力分级（Skip/Light/Standard/Deep）、S1–S3 来源层级与逐条声明标注、五个加权维度共 100 分的评分卡（75 分过线）、10 条任一命中即阻断的硬失败项，以及以四段契约（假设/验证/局限/下一步检查）收尾。带 validate.py 校验器与 35 个评测用例。作者注明无独立验证者时 agent 自评会偏宽。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四档努力分级按任务规模决定检查强度
- S1–S3 来源层级，每条实质声明需两个独立来源
- 100 分加权评分卡与 10 条硬失败门禁（75 分过线）
- 对 DOCX/PDF/PPTX/XLSX/HTML/LaTeX/Markdown 做生成后重开检查

## 适用场景

- 让 Claude Code 提交论文或报告前先过事实与引用核验
- 审计 agent 生成的表格是否能重算、文件能否正常打开
- 给毕业论文、期刊投稿类任务设置更严格的三轮修复循环

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7:  An AI agent skill for Claude Code, OpenCode, Codex, and Cursor. It adds evidence checks, domain craft minimums, and
> L60: The repository follows the Agent Skills layout: a folder with `SKILL.md` and `references/`. Copy or link it into th

## 星数曲线

```mermaid
xychart-beta
    title "Rezkymaulanaidh/rezky-agent-skill 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-14 3 → 2026-12-28 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `46612d43a440` · [字段定义](../../DATASET.md)*
