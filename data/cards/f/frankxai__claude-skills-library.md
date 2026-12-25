# frankxai/claude-skills-library

⭐ 53 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/frankxai/claude-skills-library) · [官网](https://frankx.ai/products/agentic-creator-os?utm_source=github&utm_medium=repo&utm_campaign=claude-skills-library) · 个人维护

**面向 Claude Code 等 agent 运行时的 148 个技能库与 9 个强制执行包**

两层结构：148 个自包含 SKILL.md 技能（覆盖 MCP 架构设计、代码评审、Next.js、创意制作等领域，部分在 anthropic/creative/technical 命名空间下），以及 9 个可安装的强制包（hooks、CI 脚本、漂移检查，如 estate-guard 阻止危险操作、routine-contract 验证定时任务产出）。每个技能按四级证明阶梯（validated→proven）标注验证程度，CI 校验计数一致；附带离线静态检查的 Skills Eval Kit。MIT 许可，提供 plugin/skills.sh/克隆三种安装途径。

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

- 148 个技能按四级证明阶梯标注验证程度，CI 自动校验计数
- 9 个强制包通过 hooks/CI 把技能建议变成默认约束
- 离线 Skills Eval Kit 检查 SKILL.md 质量，无模型调用
- 支持六个运行时适配，包括 Codex/Gemini CLI/Cursor 的转换路径

## 适用场景

- 给 Claude Code 安装 MCP 设计、代码评审等领域技能
- 用强制包约束 agent 仓库中的危险操作与验收标准
- 离线批量检查自己的 SKILL.md 技能质量

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### 148 Agent Skills for every skills-aware runtime, and 9 enforcement packs for Claude Code
> L147: |**Skills**|148 self-contained `SKILL.md` folders. Spec-validated frontmatter, trigger-rich descriptions, deep gui

## 星数曲线

```mermaid
xychart-beta
    title "frankxai/claude-skills-library 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-12", "2026-12-18", "2026-12-25"]
    y-axis "stars" 48 --> 54
    line [49, 51, 52, 53, 53]
```

2026-11-26 49 → 2026-12-25 53（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `373dcbaf9793` · [字段定义](../../DATASET.md)*
