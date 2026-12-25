# HarleyCoops/Math-To-Manim

⭐ 3,411 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/HarleyCoops/Math-To-Manim) · 个人维护

**把数学/物理论文文本转成 3D Manim 动画影片的 agent 流水线**

Math-To-Manim 将数学论文、Lean 4 声明或研究问题交给六阶段规划 agent，再由每个幕的 coder agent 编写 Manim 代码、渲染帧并自查修正，最终在本地合成 MP4 影片，可选附带 LaTeX 论文与 Lean 4 文件。运行依赖 Git、Python 3.11+、Node.js 18+、FFmpeg/LaTeX，通过 Claude 订阅登录（无需 API key）。中断的 run 可按 ID 恢复。另附 Prime Intellect RL 环境：376 个定理族配合确定性 verifier 与微 VM 渲染奖励，用于训练开源编码模型。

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

- 六阶段规划 + 逐幕 coder agent 编写并自查 Manim 代码的 Mythos 流水线
- 输出 MP4 影片及 planning JSON、逐幕代码、manifest 等运行记录，可 --resume 恢复
- Prime Intellect RL 环境以 AST/数学/Lean 检查与微 VM 内真实渲染 MP4 作为奖励
- 支持 Manim 与 Blender EEVEE 两种渲染路径

## 适用场景

- 把一篇数学论文摘要讲成几分钟的 3D 科普影片
- 为数学/物理教学生成可视化动画与配套笔记
- 训练能端到端渲染数学影片的开源编码模型

## 场景标签

`代码生成` `模型训练` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L29: Turn a new `openai/math` result into a 3D film of up to four minutes. This is the Mythos pipeline on Claude Fable 5
> L92: **Math-To-Manim** turns frontier mathematical papers, Lean 4 statements, and research questions into verified 3D **

## 星数曲线

```mermaid
xychart-beta
    title "HarleyCoops/Math-To-Manim 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3330 --> 3418
    line [3337, 3354, 3380, 3402, 3411]
```

2026-12-21 3,337 → 2026-12-25 3,411（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `01a508c7acc2` · [字段定义](../../DATASET.md)*
