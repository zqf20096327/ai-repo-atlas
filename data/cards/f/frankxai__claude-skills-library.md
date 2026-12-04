# frankxai/claude-skills-library

⭐ 51 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/frankxai/claude-skills-library) · [官网](https://frankx.ai/products/agentic-creator-os?utm_source=github&utm_medium=repo&utm_campaign=claude-skills-library) · 个人维护

**给 Claude Code 及支持 skills 的运行时提供 117 个 Agent 技能与 8 个执行包**

收录 117 个自包含 SKILL.md 技能（按 11 类组织）和 8 个可安装的 enforcement pack 的技能库：技能按描述触发，为 agent 注入 MCP 架构设计、代码评审、Next.js、创意制作等领域指引；pack 则以 hooks、CI 脚本、漂移检查等方式把建议变成强制门禁，如 UI 变更需审计、PR 按风险分类、例行任务须产出持久化结果。第三方技能固定到上游 commit 并可再同步，README 计数由 CI 校验。面向使用 Claude Code 或兼容 skills 运行时的开发者与团队。28 个技能带 eval suite，但均未发布运行结果。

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

- 117 个自包含 SKILL.md 技能，按 11 个类别组织并由 CI 校验计数
- 8 个 enforcement pack，以 hooks/CI 脚本/漂移检查强制执行门禁
- 第三方技能固定到上游 commit 并附带许可，可再同步
- 提供 Claude Code plugin、skills.sh（npx）与 git clone 三种安装方式

## 适用场景

- 为 Claude Code 安装 MCP、代码评审、前端等领域技能
- 给团队的仓库装上门禁，阻止无证据的"已完成"交付
- 为定时运行的 agent 接入必须写盘的 digest 原语

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L89: |**Skills**|117 self-contained `SKILL.md` folders. Spec-validated frontmatter, trigger-rich descriptions, deep guid
> L152: `scripts/generate_catalog.py`. **117 skills** across 11 categories.

## 星数曲线

```mermaid
xychart-beta
    title "frankxai/claude-skills-library 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-23", "2026-11-28", "2026-12-04"]
    y-axis "stars" 45 --> 52
    line [47, 46, 47, 48, 49, 51, 51]
```

2026-11-01 47 → 2026-12-04 51（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `f20c7549e7c9` · [字段定义](../../DATASET.md)*
