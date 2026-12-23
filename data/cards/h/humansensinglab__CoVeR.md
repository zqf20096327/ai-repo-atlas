# humansensinglab/CoVeR

⭐ 11 · 推送 2026-12-08 · [GitHub](https://github.com/humansensinglab/CoVeR) · [官网](https://humansensinglab.github.io/CoVeR/) · 组织维护

**多视角 3D 推理的 VLM 视觉 token 剪枝方法（论文代码仓库）**

CoVeR 是一篇 3DV 论文的官方仓库：提出面向多视角输入 2D VLM 的确定性、免训练 token 剪枝方法，仅基于 token 坐标选择能集体覆盖场景的 token 子集，执行精确的每场景预算。README 给出作者与机构（CMU 与 Meta Reality Labs）、arXiv 预印本链接、项目主页链接、摘要与引用条目；完整代码库尚未发布，当前页面以论文信息为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性、免训练的 token 剪枝，仅使用 token 坐标，无学习信号
- 强制精确的每场景 token 预算
- 作为即插即用模块在四个 VLM 上测试
- 约 8% 视觉 token 保留 93.5% 全 token 性能（论文声明）

## 适用场景

- 查阅 CoVeR 论文与引用信息
- 等待并跟踪完整代码库发布
- 在 VLM 多视角 3D 推理流程中了解 token 剪枝方法设计

## 场景标签

 · 领域:计算机视觉/3D 推理

## 证据(README 行号)

> L21: Achieve 93.5% of full-token performance with just 8% of the tokens! We present CoVeR - a deterministic, training-fr
> L24: - ✅ **Coming Soon**: Full CoVeR Codebase. Stay Tuned!
> L29: Representing a 3D scene as multi-view images allows 2D VLMs to reason in 3D by reusing priors from pre-training, si

## 星数曲线

```mermaid
xychart-beta
    title "humansensinglab/CoVeR 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-23"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-16 11 → 2026-12-23 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3bc80d104ce0` · [字段定义](../../DATASET.md)*
