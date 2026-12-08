# frankxai/claude-skills-library

⭐ 51 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/frankxai/claude-skills-library) · [官网](https://frankx.ai/products/agentic-creator-os?utm_source=github&utm_medium=repo&utm_campaign=claude-skills-library) · 个人维护

**为 Claude Code 等运行时提供 121 个 agent 技能与 8 个强制包**

一个可验证技能库：收录 121 个自包含 SKILL.md 技能（11 类）与 8 个可安装的 enforcement pack，每个技能按四层证明阶梯（validated/structured/specified/proven）标注成熟度，计数由 CI 脚本对照目录树自动校验。Pack 通过 hooks、CI 脚本与 drift check 把建议变成默认约束，第三方技能 pin 到上游 commit 并可再同步。面向使用 Claude Code 及六个 skills-aware 运行时的开发者；MIT 许可，另有付费 pack 与免费资产并存。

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

- 121 个技能按四层证明阶梯标注，计数在 CI 中自动校验
- 8 个 pack 通过 hooks/CI 脚本强制执行质量门槛（如无审计则阻塞 Stop）
- 第三方技能 pin 到上游 commit，带四门吸收契约
- 支持 Claude Code 插件、npx skills、git clone 三种安装方式

## 适用场景

- 为 Claude Code 或其他 skills-aware 运行时批量安装领域技能
- 给团队仓库安装强制性的代码/网页质量 gate
- 按证明等级挑选成熟度可验证的 agent 技能

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### 121 Agent Skills for every skills-aware runtime, and 8 enforcement packs for Claude Code
> L115: |**Skills**|121 self-contained `SKILL.md` folders. Spec-validated frontmatter, trigger-rich descriptions, deep gui

## 星数曲线

```mermaid
xychart-beta
    title "frankxai/claude-skills-library 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-23", "2026-11-28", "2026-12-08"]
    y-axis "stars" 45 --> 52
    line [47, 46, 47, 48, 49, 51, 51]
```

2026-11-08 47 → 2026-12-08 51（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7556bac9cfc3` · [字段定义](../../DATASET.md)*
