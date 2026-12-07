# podo/design-agent-skills

⭐ 40 · JavaScript · MIT · 推送 2026-11-17 · [GitHub](https://github.com/podo/design-agent-skills) · [官网](https://www.npmjs.com/package/design-agent-skills) · 组织维护

**为 AI 编码 agent 提供按需安装的设计技能索引目录**

面向 Claude Code、Cursor、Codex、OpenCode 等 30+ AI 编码 agent 的设计技能目录，收录 165 个技能，覆盖 UI 设计、动效、Figma 工作流、无障碍、数据可视化、演示文稿、内容设计与用户研究。采用两层结构：6 个路由目录常驻本仓库，154 个实现指针在上游仓库，agent 需要时经 npx skills add 按需拉取，并通过 symlink 一次性分发到所有已检测到的 agent 目录。安装时可选 20/~70/109 三档配置，按 18 个类别过滤；供应链方面按 official/community/experimental 分层并每周自动验证安装路径。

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

- 165 个设计技能按 18 类组织，两层路由结构（router+pointer）
- 自动检测 30+ agent 并以 symlink 共享单一技能存储
- 三级安装档位（Picks/Essentials/All）与按类别过滤
- npm run verify:installs 每周验证指针声明的安装产物

## 适用场景

- 给 Claude Code 等编码 agent 补充设计与动效技能
- 在多 agent 环境中统一管理一份技能存储
- 按类别（如无障碍、数据可视化）为项目挑选技能

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: A curated catalogue of design skills for Claude Code, Cursor, Codex, OpenCode, and 30+ other AI coding agents.
> L83: Each skill is a `SKILL.md` file in `skills/<name>/`. The catalogue is structured in two permanent tiers:

## 星数曲线

```mermaid
xychart-beta
    title "podo/design-agent-skills 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07"]
    y-axis "stars" 26 --> 41
    line [27, 32, 33, 34, 35, 36, 37, 38, 39, 40, 40]
```

2026-11-07 27 → 2026-12-07 40（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `402ea5417373` · [字段定义](../../DATASET.md)*
