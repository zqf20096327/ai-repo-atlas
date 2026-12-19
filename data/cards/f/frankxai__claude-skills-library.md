# frankxai/claude-skills-library

⭐ 53 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/frankxai/claude-skills-library) · [官网](https://frankx.ai/products/agentic-creator-os?utm_source=github&utm_medium=repo&utm_campaign=claude-skills-library) · 个人维护

**面向 Claude Code 等 skills 运行时的 148 个 Agent 技能库**

收录 148 个自包含 SKILL.md 技能与 9 个 enforcement pack（安装包），按四级验证阶梯（validated/structured/specified/proven）标注证据等级，由 CI 脚本校验目录计数。技能覆盖 MCP 架构、代码评审、工作流、Next.js 与创意制作等。支持 Claude Code 插件安装、skills.sh（npx）分发与 git clone 复制，并提供六个运行时适配说明。MIT 许可，含免费资产与付费 pack 并存的 open-core 结构。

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

- 148 个 SKILL.md 技能按四级证明阶梯标注验证程度，CI 校验计数
- 9 个 enforcement pack 通过 hooks/CI 脚本/漂移检查强制执行规则
- 支持 Claude Code 插件、skills.sh 与 git clone 三种安装路径
- 六个运行时适配器（Codex、Gemini CLI、Cursor 等文档化）

## 适用场景

- 给 Claude Code 或 skills-aware 运行时扩充领域技能
- 为 agent 工作流安装带强制机制的 pack（如代码评审门禁）
- 参考带 eval 用例的技能编写自己的 SKILL.md

## 场景标签

`提示工程` `工作流自动化` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L1: Claude Skills Library: a skills library that shows its work. Each skill climbs a four-rung proof ladder: validated, 
> L126: |**Skills**|148 self-contained `SKILL.md` folders. Spec-validated frontmatter, trigger-rich descriptions, deep gui

## 星数曲线

```mermaid
xychart-beta
    title "frankxai/claude-skills-library 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-28", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 47 --> 54
    line [48, 49, 51, 52, 53, 53]
```

2026-11-20 48 → 2026-12-19 53（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `34aec541d0f4` · [字段定义](../../DATASET.md)*
