# HarleyCoops/Math-To-Manim

⭐ 3,501 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/HarleyCoops/Math-To-Manim) · 个人维护

**把数学论文转为 3D Manim 动画影片的 LLM 流水线**

以 Python 包形式提供的动画生成流水线：输入论文摘要、Lean 4 陈述或研究问题，经六个规划阶段生成场景规格，再由多个 agent 会话分幕编写 Manim 代码、渲染并检查帧画面，最终合成为最长约四分钟的影片；支持断点续跑，可附带走 LaTeX 论文与 Lean 4 文件。运行依赖 Claude 订阅（无需 API key）、Git、Python 3.11+、Node.js、FFmpeg 与 LaTeX。另含 Prime Intellect RL 环境，用 376 个定理族训练开源编码模型生成数学影片。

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

- 六阶段规划 + 分幕编码/渲染/自查的影片流水线，输出 MP4 与 Manim 源码
- 支持 --resume 断点续跑，保留已完成阶段与幕次
- 可附加生成 LaTeX 论文与 Lean 4 文件（--companions paper,lean）
- 附 Prime Intellect RL 环境与 Manim microVM 渲染奖励机制

## 适用场景

- 把一篇数学论文的可视化讲解做成几分钟的 3D 动画
- 为数学/物理内容创作批量生成带 Manim 源码的影片
- 用编译与探针奖励训练能写 Manim 代码的开源模型

## 场景标签

`代码生成` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L37: Turn a new `openai/math` result into a 3D film of up to four minutes. This is the Mythos pipeline on Claude Fable 5
> L100: **Math-To-Manim** turns frontier mathematical papers, Lean 4 statements, and research questions into verified 3D *

## 星数曲线

```mermaid
xychart-beta
    title "HarleyCoops/Math-To-Manim 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3321 --> 3517
    line [3337, 3354, 3380, 3402, 3411, 3417, 3433, 3461, 3501]
```

2026-12-21 3,337 → 2026-12-30 3,501（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `27756ca22cce` · [字段定义](../../DATASET.md)*
