# podo/design-agent-skills

⭐ 47 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/podo/design-agent-skills) · [官网](https://www.npmjs.com/package/design-agent-skills) · 组织维护

**面向 AI 编码 agent 的设计类技能策展目录（168 项）**

为 Claude Code、Cursor、Codex、OpenCode 等 30+ AI 编码 agent 提供设计技能的策展目录，覆盖 UI 设计、动效、Figma 工作流、无障碍、数据可视化、演示、内容设计与用户研究等 18 个类别。采用两级结构：6 个路由目录常驻本仓库，154 个实现型条目为轻量指针，agent 需要时按需从上游仓库拉取完整 SKILL.md；通过 symlink 将单一存储映射到各 agent 目录。提供 Picks/Essentials/All 三档安装配置，并内置触发词重叠检查与每周安装验证脚本。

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

- 168 个设计技能条目，分 18 个类别组织
- 两级架构：6 个常驻路由目录 + 154 个按需拉取的上游指针
- 自动检测已安装的 30+ agent 并以 symlink 共享单一技能存储
- Picks/Essentials/All 三档安装与类别过滤；每周自动验证指针安装结果

## 适用场景

- 给我的 AI 编码 agent 按需添加设计类技能而不做整体下载
- 在多个 agent（Claude Code、Cursor 等）间共享同一套技能安装
- 按类别（动效/无障碍/Figma）筛选安装所需技能

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: A curated catalogue of design skills for Claude Code, Cursor, Codex, OpenCode, and 30+ other AI coding agents.
> L4: 168 skills covering UI craft, motion, Figma workflows, accessibility, data viz, presentations, PM tools, content des
> L69: **Tier 2 — Implementation pointers** (168 skills): lightweight entries that tell an agent what a skill does and how

## 星数曲线

```mermaid
xychart-beta
    title "podo/design-agent-skills 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 34 --> 48
    line [35, 36, 37, 38, 39, 40, 41, 42, 44, 45, 46, 47, 47]
```

2026-11-24 35 → 2026-12-23 47（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `59efb48dff97` · [字段定义](../../DATASET.md)*
