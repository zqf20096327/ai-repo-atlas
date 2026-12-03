# cloverx-id/luminamoon

⭐ 4 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/cloverx-id/luminamoon) · [官网](https://cloverx-id.github.io/luminamoon/) · 个人维护

**面向开发者的低精度优化器与多模态数据处理 monorepo**

PROJECT LOOMY 的官方参考实现与中央 monorepo，以 Rust + Python 提供 LuminaV 低精度优化器（TD-/CLM 单双缓冲拓扑、随机舍入、信任域约束）、多模态数据引擎（SIMD 文本规范化、StringTensor、MinHash 去重、PII 掩码、断点恢复）与基于 Z3 的形式化验证套件。通过 PyPI 编译 wheel 安装，或用 Maturin 从源码构建，暴露 PyTorch/NumPy/HuggingFace 互操作接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LuminaV v1.5.3 优化器：CPU SIMD (AVX-512/AVX2)、Vulkan UMA、Triton AOT/JIT 内核
- 数据引擎：SIMD 文本规范化、Shannon 质量过滤、MinHash/XXH3 去重、PII 掩码
- Z3 SMT 求解器不变式与数值一致性审计的形式化验证套件
- 软件版本与算法规范双版本轨道，本地离线版本解析

## 适用场景

- 在 PyTorch 训练中使用 bfloat16/float16 低精度优化器
- 大规模多模态数据集的预处理、去重与质量过滤
- 对优化器数值行为做形式化验证与基准测试

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: **Loomy(`luminamoon`)** is the official reference implementation and central monorepo of **PROJECT LOOMY**, providin
> L26: |**LuminaV Optimizer**|`optimizer/`|`Active` (Spec `v1.5.3`)|Canonical LuminaV v1.5.3 optimizer engine with CPU SIM
> L31: |**Python Package**|`python/luminamoon/`|`Active` (`v1.0.6.post1`)|Unified free-threaded (`abi3t`) Python namespace

## 星数曲线

```mermaid
xychart-beta
    title "cloverx-id/luminamoon 星数(近 3 点)"
    x-axis ["2026-10-26", "2026-12-02", "2026-12-03"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-10-26 3 → 2026-12-03 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `9d5a14787273` · [字段定义](../../DATASET.md)*
