# deepseek-ai/DeepEP-Ascend

⭐ 392 · C++ · 推送 2026-12-23 · [GitHub](https://github.com/deepseek-ai/DeepEP-Ascend) · 组织维护 · 中文 README

**面向华为昇腾 NPU 的 MoE 训练/推理通信库**

面向华为昇腾 NPU 的机器学习训练与推理通信库，提供 MoE dispatch/combine 的专家并行 all-to-all（含 FP8 dispatch 与延迟 epilogue），以及 PP、CP/DP Bucket 集合通信、Engram 远端内存访问等原语。公开 buffer API 与 NVIDIA 版 DeepEP 对齐，Ascend C 内核经 DeepJIT 运行时编译。需 Ascend 950 硬件与 CANN 工具链，PP/Engram/Bucket 仍处实验阶段，性能数据基于特定 PoC HDK 配置采集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- MoE 专家并行 all-to-all：FP8 dispatch、BF16 combine、延迟 epilogue
- EPBuffer/PPBuffer/EngramBuffer/BucketBuffer 四类 buffer 接口，API 对齐 DeepEP V2.5
- Ascend C 内核通过 DeepJIT 在运行时编译，带 EP_JIT_* 环境变量控制
- 专家负载均衡接口：冗余映射、权重预取、梯度规约

## 适用场景

- 在昇腾集群上训练 MoE 大模型时的 EP 通信
- 推理 prefill/decoding 阶段复用同一 EPBuffer 接口
- 流水线并行与上下文/数据并行的集合通信（实验阶段）

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **（中文介绍）**DeepEP-Ascend 是面向华为昇腾 NPU 的高性能机器学习训练与推理通信库，提供 MoE dispatch/combine 的专家并行（EP）all-to-all，支持 FP8 dispatch 和延迟
> L30: - CANN with Ascend C, the Bisheng compiler, HCCL headers, and HCOMM headers and libraries.
> L59: Training, inference prefill and decoding share the same `EPBuffer` interface and the `deep_ep` Python package name.

## 星数曲线

```mermaid
xychart-beta
    title "deepseek-ai/DeepEP-Ascend 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 295 --> 400
    line [303, 329, 345, 349, 354, 363, 368, 369, 370, 371, 375, 377, 378, 383, 384, 385, 386, 387, 390, 392, 392]
```

2026-11-27 303 → 2026-12-26 392（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `48cc267273af` · [字段定义](../../DATASET.md)*
