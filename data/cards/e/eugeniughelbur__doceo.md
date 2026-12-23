# eugeniughelbur/doceo

⭐ 20 · MIT · 推送 2026-11-05 · [GitHub](https://github.com/eugeniughelbur/doceo) · 个人维护

**Claude Code 技能：把任何主题变成带记忆与反馈环的一屏可视化课程**

作为 Claude Code 技能运行，用户用 /doceo 命令输入概念、URL、文件或代码目录，生成固定结构的一屏课程：一句话回答、SVG/Mermaid 图示、类比、自测小题，并输出 HTML 页面与 markdown 笔记。每次课后询问反馈，反馈沉淀为教学规则写入本地记忆文件夹（profile/learnings/maps），后续课程先读规则再讲解。数据全部存本地，无需 API key 或外部服务；Obsidian 目录合适但非必需。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定课程骨架：答案/图示/类比/自测，控制在一屏内
- 本地记忆文件夹：profile、教学规则、领域地图，课程间互相衔接
- 课后单一反馈问题转化为持久教学规则的自改进环
- 每课产出渲染 HTML 页与含 Mermaid 图的 markdown 笔记

## 适用场景

- 快速理解陌生代码仓库或目录的职责与数据流
- 学习新概念（如 LLM、OAuth、CAP 定理）时获得结构化一屏讲解
- 把报错信息变成解释原理的课程而非只给修复方案
- 在长期学习过程中让课程基于已学内容递进

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: An open-source **AI tutor skill for Claude Code**. Point it at anything you don't understand and instead of a wall o
> L211: A Claude Code skill that works as a personal AI tutor: it turns any topic, codebase, file, or URL into a one-scree

## 星数曲线

```mermaid
xychart-beta
    title "eugeniughelbur/doceo 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-04", "2026-12-21", "2026-12-23"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-24 17 → 2026-12-23 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3786582591ac` · [字段定义](../../DATASET.md)*
