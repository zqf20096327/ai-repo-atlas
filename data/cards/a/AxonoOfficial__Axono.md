# AxonoOfficial/Axono

⭐ 32 · Python · Apache-2.0 · 推送 2026-10-27 · [GitHub](https://github.com/AxonoOfficial/Axono) · [官网](https://axono.org) · 组织维护 · 中文 README

**面向教学与研究原型的轻量级张量与推理库**

Axono 自述为轻量级人工智能算法库，提供张量抽象与算子接口，目标用途为教学、研究与原型开发。支持 int8–float64 多种精度、CUDA 加速（cuBLASLt、CUDA Graph 捕获回放、融合 kernel）、FP16 混合推理，以及 SDPA/RoPE/KV Cache 等 LLM 算子与自研 AXM1 权重格式。Linux/Windows 均通过源码编译或 wheel 安装；附 Qwen3-VL-2B 图文推理示例，该示例依赖 torch、transformers 等外部库，且当前不支持纯文本与多轮对话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 张量与 nn 模块接口：Linear/Embedding/LayerNorm/RMSNorm 等
- CUDA 加速路径：cuBLASLt、CUDA Graph 捕获回放、融合算子
- LLM 算子：SDPA（原生 GQA）、RoPE/M-RoPE、KV Cache、flash-decoding
- AXM1 权重格式支持 fp16 存储与 memmap 零拷贝映射

## 适用场景

- 在教学中演示张量运算与算子实现
- 为模型原型开发搭建简洁的张量接口
- 在 NVIDIA GPU 上运行 FP16 混合推理
- 运行 Qwen3-VL-2B 图文推理示例

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Axono 是一个轻量级的人工智能算法库，旨在为教学、研究与原型开发提供简洁可扩展的张量与算子接口。
> L28:  - LLM 算子：SDPA（原生 GQA）、RoPE / M-RoPE、KV Cache、`axono.gqa_decode_attention`（split-K flash-decoding）
> L32: - CUDA 加速：

## 星数曲线

```mermaid
xychart-beta
    title "AxonoOfficial/Axono 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-23", "2026-12-04", "2026-12-10"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-11 30 → 2026-12-10 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a8442a56ebc6` · [字段定义](../../DATASET.md)*
