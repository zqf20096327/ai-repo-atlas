# frankxai/claude-skills-library

⭐ 53 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/frankxai/claude-skills-library) · [官网](https://frankx.ai/products/agentic-creator-os?utm_source=github&utm_medium=repo&utm_campaign=claude-skills-library) · 个人维护

**给 Claude Code 等 skills 运行时提供 148 个 agent 技能库**

面向 Claude Code 及其他 skills-aware 运行时的技能库，含 148 个自包含 SKILL.md 技能与 9 个带强制机制的 pack。每个技能按四级证明阶梯（validated/structured/specified/proven）标注成熟度，由脚本从文件夹内容读取并在 CI 中校验计数。pack 通过 hooks、CI 脚本与漂移检查将技能建议变为默认约束。提供三种安装方式（Claude Code 插件、skills.sh、git clone 复制），另附离线静态检查工具 skills-eval-kit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 148 个 SKILL.md 技能与 9 个可安装 pack 两层结构
- 四级证明阶梯由脚本读取文件夹内容并在 CI 校验
- pack 通过 PreToolUse/Stop hooks 与 CI 工作流强制执行门禁
- skills-eval-kit：离线静态检查技能文件，无依赖无模型调用

## 适用场景

- 为 Claude Code 补充 MCP 设计、代码评审、工作流等领域技能
- 将六种运行时（含 Codex、Gemini CLI、Cursor）适配同一套技能
- 用 pack 在 CI 和 hooks 中强制执行代码与文档质量门禁
- 用 skills-eval-kit 离线检查自己写的技能文件质量

## 场景标签

`提示工程` `代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: Claude Skills Library: a skills library that shows its work. Each skill climbs a four-rung proof ladder: validated, 
> L5: ### 148 Agent Skills for every skills-aware runtime, and 9 enforcement packs for Claude Code
> L147: |**Skills**|148 self-contained `SKILL.md` folders. Spec-validated frontmatter, trigger-rich descriptions, deep gui

## 星数曲线

```mermaid
xychart-beta
    title "frankxai/claude-skills-library 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-12", "2026-12-18", "2026-12-24"]
    y-axis "stars" 48 --> 54
    line [49, 51, 52, 53, 53]
```

2026-11-25 49 → 2026-12-24 53（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5435b9b6f792` · [字段定义](../../DATASET.md)*
