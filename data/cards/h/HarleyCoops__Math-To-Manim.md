# HarleyCoops/Math-To-Manim

⭐ 3,433 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/HarleyCoops/Math-To-Manim) · 个人维护

**用 LLM 将数学论文与研究问题生成 3D 数学动画的流水线**

将前沿数学论文、Lean 4 陈述和研究问题作为输入，通过多阶段规划（六阶段场景规格）再由按幕分工的编码代理编写 Manim 代码、渲染草稿帧并自我修正，最终在本机渲染并拼接出最长约四分钟的 3D 数学和物理影片，可选附带 LaTeX 论文与 Lean 4 文件。运行依赖本机 Git、Python 3.11+、Node.js 18+、FFmpeg 与 LaTeX 环境，通过 Claude 订阅登录驱动，无需 API key。另含 Prime Intellect RL 环境，用确定性校验与 microVM 渲染奖励训练开源编码模型。渲染整片耗时约 70-90 分钟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六阶段规划 + 每幕独立编码代理的 Mythos 流水线，支持断点续跑（--resume）
- 输出 1080p MP4 影片及规划文件、分幕代码与合并 Manim 源码
- 可选 --companions paper,lean 同时生成 LaTeX 论文与 Lean 4 文件
- Prime Intellect 闭环 RL 环境：376 定理族 + microVM 内真实 MP4 渲染校验作奖励

## 适用场景

- 把一篇数学/物理论文变成可讲解的 3D 动画影片
- 为教学或科普制作 Manim 数学分镜
- 研究用闭环 RL 训练能写 Manim 代码的模型

## 场景标签

`代码生成` `模型训练` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L29: Turn a new `openai/math` result into a 3D film of up to four minutes. This is the Mythos pipeline on Claude Fable 5
> L92: **Math-To-Manim** turns frontier mathematical papers, Lean 4 statements, and research questions into verified 3D **
> L33: Use Terminal on a Mac or Git Bash on a PC, which comes with Git for Windows. Sign in with a Claude subscription tha

## 星数曲线

```mermaid
xychart-beta
    title "HarleyCoops/Math-To-Manim 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3328 --> 3442
    line [3337, 3354, 3380, 3402, 3411, 3417, 3433]
```

2026-12-21 3,337 → 2026-12-27 3,433（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `78a3e8d8d443` · [字段定义](../../DATASET.md)*
