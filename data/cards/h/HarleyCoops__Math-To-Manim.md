# HarleyCoops/Math-To-Manim

⭐ 3,337 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/HarleyCoops/Math-To-Manim) · 个人维护

**从文本与论文生成数学物理 3D 动画并提供 RL 渲染训练环境**

Math-To-Manim 将数学论文、Lean 4 陈述与研究问题转化为经校验的 3D Manim 与 Blender EEVEE 动画影片。机制上提供两类能力：一是通过 Astra 等多阶段流程（数学/分镜/Manim 场景分工、渲染审计）从一次提示生成影片；二是构建 Prime Intellect Model Factory 闭环 RL 环境，将 376 个定理族与隔离 Manim microVM 渲染器打包为 verifiers.v1 wheel，用确定性 AST/数学/Lean 检查与真实 MP4 编译探针对 GRPO 训练打分。MIT 许可，Python 3.11+ 运行，附大量展示影片与运行记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多阶段动画生成流程：教学排序、分镜、Manim 场景分工与帧审计
- 376 个定理族的 verifiers.v1 评分环境与隔离 Manim microVM 渲染器
- 确定性奖励评分：AST 语法、数学/Lean 保真、MP4 真实编译与关键帧探针
- 附带 30+ 部数学/物理主题影片与运行记录档案

## 适用场景

- 把一篇数学论文或猜想变成可讲解的 3D 动画影片
- 为数学渲染代码生成模型搭建可验证奖励的 RL 训练环境
- 为科普/教学场景批量产出带校验状态的数学可视化

## 场景标签

`代码生成` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L27: **Math-To-Manim** turns frontier mathematical papers, Lean 4 statements, and research questions into verified 3D **
> L121: Instead of relying on human labelers or static code linting, Math-To-Manim packages **376 theorem families** from 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `68f3982a944c` · [字段定义](../../DATASET.md)*
