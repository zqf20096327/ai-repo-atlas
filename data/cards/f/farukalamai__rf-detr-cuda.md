# farukalamai/rf-detr-cuda

⭐ 10 · Cuda · 推送 2026-07-24 · [GitHub](https://github.com/farukalamai/rf-detr-cuda) · 个人维护

**RF-DETR 计算关键内核的从零 CUDA 实现与教程**

以 CUDA 从零实现实时目标检测模型 RF-DETR 中的计算关键内核，每个内核按 naive→fused→optimized 三层实现并附基准测试，结果发布于配套 Medium 博客系列。已完成的博客部分覆盖融合图像预处理（四步合为单次 pass）与双线性网格采样，涉及纹理对象、向量化读取、线程分配等 CUDA 概念；多尺度可变形注意力部分标注为计划中。通过 git clone 获取源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个内核提供 naive/fused/optimized 三层实现并发布基准数据
- 融合图像预处理内核将 4 步合并为单次 pass
- 双线性网格采样实现覆盖 CUDA 纹理对象与硬件插值
- 配套 Medium 博客系列逐步讲解

## 适用场景

- 学习 RF-DETR 推理内核的 CUDA 实现细节
- 研究内核融合与内存访问优化对 GPU 性能的影响
- 参考三层次实现方法优化检测模型算子

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: From-scratch CUDA implementation of the compute-critical kernels in
> L7: Each kernel is implemented in three tiers: naive → fused → optimized.

## 星数曲线

```mermaid
xychart-beta
    title "farukalamai/rf-detr-cuda 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0a9ab67e0152` · [字段定义](../../DATASET.md)*
