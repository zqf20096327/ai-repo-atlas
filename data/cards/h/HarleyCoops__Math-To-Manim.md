# HarleyCoops/Math-To-Manim

⭐ 3,521 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/HarleyCoops/Math-To-Manim) · 个人维护

**把数学/物理论文转成 Manim 3D 动画电影的 LLM 流水线**

面向数学与物理研究内容的可视化工具：将论文、Lean 4 陈述或研究问题经六阶段规划生成场景规格，由多个编码 agent 逐幕编写 Manim 代码、渲染并自检帧画面，最终合成为最长四分钟的 1080p 影片，输出包含 MP4、规划文件与运行记录。提供 Mythos（Claude Code 订阅登录，无需 API key）与 Astra（Codex）两条流水线，支持中断后按 run ID 恢复，并附带 Prime Intellect RL 环境用于训练开源编码模型。运行依赖 Git、Python 3.11+、Node.js 18+、FFmpeg 与 LaTeX。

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

- 六阶段规划 prompt 将论文摘要转成场景规格，逐幕编码并检查渲染帧
- 支持 --resume 按 run ID 恢复中断的渲染任务
- 可选 --companions 同时产出 LaTeX 论文与 Lean 4 文件
- 附带 Prime Intellect RL 环境（m2m-openai-math）训练开源编码模型

## 适用场景

- 把一篇数学/物理论文的核心结论做成 3 分钟讲解动画
- 为教学视频批量生成带运行记录的 Manim 场景代码
- 用 RL 环境训练模型端到端生成数学动画

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L62: Turn a new `openai/math` result into a 3D film of up to four minutes. This is the Mythos pipeline on Claude Fable 5
> L134: **Math-To-Manim** turns frontier mathematical papers, Lean 4 statements, and research questions into verified 3D *

## 星数曲线

```mermaid
xychart-beta
    title "HarleyCoops/Math-To-Manim 星数(近 12 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3319 --> 3539
    line [3337, 3354, 3380, 3402, 3411, 3417, 3433, 3461, 3501, 3514, 3521, 3521]
```

2026-12-21 3,337 → 2027-01-02 3,521（+184）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6b8f5d3a21ae` · [字段定义](../../DATASET.md)*
