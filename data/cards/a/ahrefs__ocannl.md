# ahrefs/ocannl

⭐ 119 · OCaml · BSD-2-Clause · 推送 2026-12-09 · [GitHub](https://github.com/ahrefs/ocannl) · [官网](https://ahrefs.github.io/ocannl/docs/) · 组织维护

**OCaml 从零编译的深度学习框架：自动微分+形状推断**

从零构建的编译型深度学习框架，实现反向传播（一阶反向模式自动微分）与形状推断，可将高层张量表示编译至 for 循环级代码。张量轴分为 batch/input/output 三类，支持扩展 einsum 记法、静态索引、混合精度与双向精度推断。提供 %op/%cd 两个语法扩展抽象层，后端包括 CUDA、Metal、HIP。通过 opam pin 方式安装，尚未发布到 opam 仓库；文档含教程、幻灯片与 workshop 文章。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 从零实现的编译型深度学习框架，含反向传播自动微分与形状推断
- 显著扩展的 einsum 记法与形状推断集成，支持静态索引
- 混合精度计算与双向精度推断
- 多后端：CUDA 12.8+、Metal MSL 3.1+、HIP/ROCm

## 适用场景

- 在 OCaml 生态中构建与训练神经网络
- 需要形状推断与维度语义校验的张量程序开发
- 在 CUDA/Metal/HIP 后端上编译执行训练步骤

## 场景标签

 · 领域:机器学习框架/开发工具

## 证据(README 行号)

> L7: * A from-scratch, compiled Deep Learning framework.
> L8: * Implements backpropagation (i.e. first-order reverse mode autodiff) and shape inference.

## 星数曲线

```mermaid
xychart-beta
    title "ahrefs/ocannl 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-11-26", "2026-11-27", "2026-12-11"]
    y-axis "stars" 116 --> 120
    line [118, 117, 118, 119, 119]
```

2026-11-12 118 → 2026-12-11 119（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a044eb42add7` · [字段定义](../../DATASET.md)*
