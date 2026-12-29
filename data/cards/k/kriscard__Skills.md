# kriscard/Skills

⭐ 16 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kriscard/Skills) · 个人维护

**按领域组织的 agent 技能集：覆盖开发/写作/效率/知识管理**

一组以 SKILL.md 形式组织的 agent 技能集合，按产品工程、开发、Obsidian、写作、效率、dotfiles、学习七个领域编目，含 kstack/orchestrate 等工作流协调技能。技能依赖宿主 agent 的工具与认证运行，不随本仓库附带独立运行时；提供 Skills CLI 全局安装命令，本地开发需 Node.js 18+ 与 pnpm 9+，并用 pnpm run validate 校验结构。README 说明 code-review 替代旧 review/pr-review 技能的迁移事项。MIT 许可。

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

- 七个领域共 50+ 个 SKILL.md 技能（开发、Obsidian、写作等）
- kstack/orchestrate 工作流协调技能，复用宿主工具与认证
- npx skills CLI 全局安装与更新
- pnpm validate 校验技能结构、frontmatter 与引用

## 适用场景

- 让 coding agent 按技能执行调试、code review、重构等工程任务
- 在 Obsidian 笔记库中用 agent 做笔记分类、周回顾与知识召回
- 为团队沉淀可复用的 agent 工作流与验证清单

## 场景标签

`代码审查` `编码 Agent` `知识库管理` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Portable agent skills for product engineering, software development, Obsidian, writing, productivity, dotfiles, and 
> L43: ## Skill catalog
> L145: Every skill has a `SKILL.md` with frontmatter and instructions. Larger skills use `references/` for progressive di

## 星数曲线

```mermaid
xychart-beta
    title "kriscard/Skills 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7ebfc62d4254` · [字段定义](../../DATASET.md)*
