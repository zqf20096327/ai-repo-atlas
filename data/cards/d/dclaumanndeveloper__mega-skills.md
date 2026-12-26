# dclaumanndeveloper/mega-skills

⭐ 4 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/dclaumanndeveloper/mega-skills) · 个人维护

**面向 AI 编码 agent 的 450+ 技能策展目录（EN/PT 双语）**

以 skills/<name>/SKILL.md 一技能一文件夹的形式，为 AI 编码 agent 提供覆盖安全、架构、数据、开发、交付、运维、AI 工程、教育、内容生产与工程管理的工作流程清单；每个技能声明使用时机、执行步骤与交付前验证项。条目英/葡双语并经 CI 检查格式一致性，通过 npx skills add 安装器、按角色的捆绑包（11-12 个技能）或单技能安装到 Claude Code、Codex、Cursor、Antigravity 等支持的 agent，另带本地用量面板记录执行统计。目录总数标注为 497。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 497 个 SKILL.md 技能按 10 个领域组织，双语（英/葡）且 CI 强制一致
- npx skills add 安装器支持全量/捆绑包/单技能安装到多种 agent
- 审计类技能默认只读模式，实现模式需显式授权
- 本地用量面板（Node）记录执行次数、成功率、token 估算与目录覆盖率

## 适用场景

- 给 Claude Code / Codex / Cursor 安装成套的工作流技能
- 按角色选用安全或运维等领域的技能捆绑包
- 用统一发现报告格式汇总多技能审查结果

## 场景标签

`编码 Agent` `网络安全` `精选清单` · 领域:编码与开发

## 证据(README 行号)

> L3: > **English first, Português abaixo.** A curated collection of skills for AI coding agents across security, architec
> L7: - One skill per folder: `skills/<name>/SKILL.md`, usable alone or chained with related skills.
> L8: - Every skill follows the same format and is checked in CI (`scripts/check-conventions.py`): frontmatter, bilingual 

## 星数曲线

```mermaid
xychart-beta
    title "dclaumanndeveloper/mega-skills 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-24 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5f68bb47f214` · [字段定义](../../DATASET.md)*
