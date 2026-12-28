# uxlfoundation/oneDNN

⭐ 4,116 · C++ · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/uxlfoundation/oneDNN) · [官网](http://uxlfoundation.github.io/oneDNN/) · 组织维护

**为深度学习推理提供 CPU/GPU 优化算子的加速库**

oneDNN 是 UXL Foundation 旗下的开源跨平台深度学习算子库，提供矩阵乘、卷积、注意力、归一化等操作的高优化实现，作为 PyTorch、TensorFlow、OpenVINO 等框架的加速层使用。运行时检测硬件特性并 JIT 生成针对指令集、核数与缓存尺寸的内核；支持 f32 到 f4/u4 等低精度数据类型与量化方案，Graph API 可融合 SDPA/GQA 等模式。README 建议深度学习实践者通过上层框架使用而非直接调用。安装途径包括 conda-forge、GitHub 预编译包、Intel oneAPI 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 API 覆盖 Intel 64/AMD64、AArch64、RISC-V CPU 与 Intel GPU
- 运行时硬件检测并 JIT 生成针对指令集/核数/缓存的内核
- 支持 f32/bf16/f16/f8/f4/u8/s8/u4/s4 低精度类型与多种量化方案
- Post-ops 融合与 Graph API 支持 SDPA、GQA 模式融合

## 适用场景

- 为 PyTorch/TensorFlow 等框架提供底层算子加速
- 在 Intel CPU/GPU 上做低精度量化推理
- 针对特定 CPU 指令集定制构建优化的推理后端

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L19: **oneDNN is an open-source, cross-platform library of optimized deep learning
> L22: normalization, and other operations, and is the acceleration layer behind
> L40: * **Low-precision inference:** Supports `f32`, `bf16`, `f16`, `f8`, `f4`,

## 星数曲线

```mermaid
xychart-beta
    title "uxlfoundation/oneDNN 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 4097 --> 4117
    line [4099, 4098, 4100, 4101, 4102, 4103, 4104, 4106, 4107, 4108, 4110, 4111, 4112, 4113, 4114, 4115, 4116, 4116]
```

2026-11-29 4,099 → 2026-12-28 4,116（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `995fb792f2d1` · [字段定义](../../DATASET.md)*
