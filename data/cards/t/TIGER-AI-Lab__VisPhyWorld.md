# TIGER-AI-Lab/VisPhyWorld

⭐ 15 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/TIGER-AI-Lab/VisPhyWorld) · [官网](https://tiger-ai-lab.github.io/VisPhyWorld/) · 组织维护

**评测 MLLM 物理推理的代码驱动视频重建基准框架**

VisPhyWorld 是一套执行式物理推理评测框架：给定视频观测，被测 LLM/MLLM 需生成可运行的仿真代码，在固定物理引擎（Three.js/P5.js/SVG 管线）下重模拟预测未来运动，再与真值对比。配套 VisPhyBench 含 209 个评测场景（来自 108 个物理模板），每个样本附首帧检测 JSON（物体、颜色、位置、bbox）用于锚定代码生成，支持重建、运动、整体/LLM 类多族指标。渲染依赖 FFmpeg 与 Node.js/Puppeteer。面向研究 MLLM 物理理解能力的科研人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代码驱动重模拟协议：模型输出可执行仿真代码，失败可归因到显式动力学
- VisPhyBench 含 209 个场景（2D + 透视渲染 3D），覆盖接触/遮挡与深度交互
- 多族诊断指标：重建、运动、整体/LLM-based 等
- 每样本附首帧检测 JSON（物体/颜色/位置/bbox/尺寸）锚定代码生成

## 适用场景

- 评测 MLLM 是否真正推断物理参数与动力学
- 对模型在 2D/3D 场景的物理推理做可诊断的差距分析
- 可视化对比不同模型/引擎下的重建视频（GT vs generated）

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: VisPhyWorld evaluates physical reasoning by turning a model's prediction into an **executable hypothesis**: given v
> L24: Most existing benchmarks rely on recognition-style protocols such as Visual Question Answering (VQA) and Violation 
> L44: ### 2) Install runtime tools (FFmpeg + Node.js)

## 星数曲线

```mermaid
xychart-beta
    title "TIGER-AI-Lab/VisPhyWorld 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [16, 15, 15]
```

2026-11-30 16 → 2026-12-29 15（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0b2444eb5673` · [字段定义](../../DATASET.md)*
