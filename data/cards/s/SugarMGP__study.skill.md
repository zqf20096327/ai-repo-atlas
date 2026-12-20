# SugarMGP/study.skill

⭐ 22 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/SugarMGP/study.skill) · 个人维护 · 中文 README

**把教材做成可交互课件的 Agent 技能：备课、做题、导出分享**

一个可安装到智能体的 Skill：用户给出教材或学习目标后，Agent 在 ~/Learning 下生成结构化课程（README.md 概览、syllabus.md 路线、编号目录中的 content.md），通过 Python 标准库播放器在浏览器中阅读、单步观察教学机模拟并作答，还可导出为单个 HTML 文件分享。提供课件深度与布局检查脚本用于验收。播放器需 Python 3.11+，浏览器联网加载 CDN，无需安装 Python 包或构建前端；README 声明当前为开发版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从教材/学习目标生成含讲义、模拟与习题的交互课件
- 播放器仅用 Python 3.11+ 标准库，可导出单文件 HTML 分享
- 提供课件深度检查与浏览器逐页布局检查的验收脚本
- 模拟器通过 Web Worker 和 QuickJS 在浏览器内计算

## 适用场景

- 把一份教材按自己基础生成配套讲义和练习题
- 在体系结构图上单步观察 PC、总线和寄存器变化来理解难点
- 把生成的课程导出为 HTML 分享给同学

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: 把教材、讲义或学习目标做成一套可编辑的交互课件。你可以在浏览器里读讲义、改参数、单步观察、做题，也可以把一节或整门课分享成一个 HTML 文件。
> L30: 也可以将包含 SKILL.md、references、scripts、viewer 的完整目录作为 study 放进智能体的技能目录。已有同名副本时先核对安装位置，避免用旧版制作新课。播放器使用 Python 3.11+ 标准库，
> L44: 默认在 ~/Learning 下新建独立课程。README.md 是课程概览，syllabus.md 是完整路线，编号目录中的 content.md 和图片是实际发布的页面。只需编辑对应文件、复核后刷新，分享文件按需重新导出。没有

## 星数曲线

```mermaid
xychart-beta
    title "SugarMGP/study.skill 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-03", "2026-12-16", "2026-12-20"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-21 20 → 2026-12-20 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `0b3ce9d61199` · [字段定义](../../DATASET.md)*
