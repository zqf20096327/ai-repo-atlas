# Jittor/jittor

⭐ 3,243 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Jittor/jittor) · [官网](https://cg.cs.tsinghua.edu.cn/jittor/) · 组织维护 · 中文 README

**基于即时编译与元算子的深度学习框架**

Jittor 提供 Python 动态图、自动微分和神经网络接口，基于 JIT 编译按需编译算子，核心由 C++ 实现并经 Python 调用。支持 CPU 与 CUDA 后端，平台说明中列出对昇腾 NPU 的覆盖范围差异；另有可选的 jittor-compat 提供 Torch 风格接口。安装需 Git、支持 OpenMP 的 C++ 编译器，首次运行编译核心与内核并复用缓存，GPU 需自备 NVIDIA 驱动与 CUDA 工具链。面向需要训练或推理模型的开发者与研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 JIT 编译与元算子的执行机制，按实际计算需求编译算子
- 提供 Python 动态图、自动微分与神经网络接口
- 可选 jittor-compat 提供 Torch 风格兼容前端
- 支持 CPU、CUDA、昇腾 NPU 等计算硬件（功能覆盖各有差异）

## 适用场景

- 用原生 Jittor API 编写并训练深度学习模型
- 将依赖 import torch 的项目迁移到 jittor-compat 接口
- 在 CUDA GPU 或昇腾 NPU 上执行模型训练与推理

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: **基于即时编译与元算子的深度学习框架。**
> L9: Jittor 提供 Python 动态图、自动微分和神经网络接口，按实际计算需求编译算子。
> L28: |Jittor 核心|张量、自动微分、模型训练、JIT 编译与设备执行|快速开始|

## 星数曲线

```mermaid
xychart-beta
    title "Jittor/jittor 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-24", "2026-12-27", "2027-01-01"]
    y-axis "stars" 3240 --> 3244
    line [3241, 3242, 3243, 3242, 3241, 3242, 3243, 3243]
```

2026-12-02 3,241 → 2027-01-01 3,243（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d29959f8b3a6` · [字段定义](../../DATASET.md)*
