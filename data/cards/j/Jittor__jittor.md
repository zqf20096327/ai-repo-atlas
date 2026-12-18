# Jittor/jittor

⭐ 3,241 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Jittor/jittor) · [官网](https://cg.cs.tsinghua.edu.cn/jittor/) · 组织维护 · 中文 README

**研究者的 JIT 编译深度学习框架，含自动微分训练**

基于即时编译与元算子的深度学习框架，提供 Python 动态图、自动微分与神经网络接口，按需编译算子执行。面向模型研究与训练用户，可选 jittor-compat 提供 Torch 风格接口。支持 CPU/CUDA/昇腾 NPU 多后端；本机编译内核，需 Python、C++ 编译器与 OpenMP，首次运行构建缓存可能耗时数分钟至 10-20 分钟。vLLM、Transformers 等下游集成由 JittorEcosystem 仓库维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JIT 编译与元算子机制的深度学习框架，含自动微分与 nn 接口
- jittor-compat 提供 Torch 风格兼容前端
- CUDA 环境可通过 pip extras 一键安装（含 cuBLAS/cuDNN/NCCL）
- 支持昇腾 NPU 后端

## 适用场景

- 编写和训练自己的深度学习模型
- 在 CUDA GPU 或昇腾 NPU 上运行训练与推理
- 用 Torch 风格接口迁移现有模型代码

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: **基于即时编译与元算子的深度学习框架。**
> L9: Jittor 提供 Python 动态图、自动微分和神经网络接口，按实际计算需求编译算子。
> L145: vLLM、Transformers、verl 等下游集成在

## 星数曲线

```mermaid
xychart-beta
    title "Jittor/jittor 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18"]
    y-axis "stars" 3240 --> 3244
    line [3242, 3241, 3242, 3241, 3242, 3243, 3242, 3241, 3241]
```

2026-11-19 3,242 → 2026-12-18 3,241（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `14209c6dae5b` · [字段定义](../../DATASET.md)*
