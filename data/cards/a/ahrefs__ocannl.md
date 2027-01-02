# ahrefs/ocannl

⭐ 120 · OCaml · BSD-2-Clause · 推送 2027-01-01 · [GitHub](https://github.com/ahrefs/ocannl) · [官网](https://ahrefs.github.io/ocannl/docs/) · 组织维护

**OCaml 编写的从零编译深度学习框架：反向传播+形状推断**

一个以 OCaml 编写、从零实现的编译型深度学习框架，实现一阶反向模式自动微分与形状推断，可将张量表达式一直编译到 for 循环。张量轴按 batch/input/output 分类，扩展的 einsum 记法与形状推断集成，支持混合精度与双向精度推断。经 opam 安装（尚未进入 opam 仓库，需 pin）；CUDA/Metal/HIP 为可选 GPU 后端，分别要求 CUDA 12.8、MSL 3.1 与 ROCm。由 Ahrefs 赞助维护，面向 OCaml 社区的深度学习开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一阶反向模式自动微分与集成的形状推断
- 扩展 einsum 记法、静态索引与 batch 轴切片操作
- 支持混合精度计算与双向精度推断
- reproducible/performance/approximate 三种配置预设与 autotune 调度层

## 适用场景

- 在 OCaml 项目中定义、训练神经网络模型
- 需要带维度语义校验的形状推断与 einsum 记法
- 在 CUDA/Metal/HIP 后端上编译并运行张量程序
- 通过 makemour 教程逐步学习框架用法

## 场景标签

 · 领域:机器学习/深度学习框架

## 证据(README 行号)

> L7: * A from-scratch, compiled Deep Learning framework.
> L8: * Implements backpropagation (i.e. first-order reverse mode autodiff) and shape inference.
> L31: OCANNL is not in the opam repository. Pin a release from its tag without installing anything, then install `neural_

## 星数曲线

```mermaid
xychart-beta
    title "ahrefs/ocannl 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-02"]
    y-axis "stars" 118 --> 121
    line [119, 120, 120]
```

2026-12-03 119 → 2027-01-02 120（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5aa4a0e80d12` · [字段定义](../../DATASET.md)*
