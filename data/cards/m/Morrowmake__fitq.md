# Morrowmake/fitq

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Morrowmake/fitq) · 组织维护

**面向大模型的开源权重压缩格式与量化转换工具链**

FITQ 定义了一种面向稠密与 MoE 大模型的开放权重压缩格式：单个 .fitq 文件设计为可在 GPU 与统一内存加速器上运行，仓库内含格式规范、C99 参考解码器、Python 读取器、一致性测试向量，以及开源转换器（fitq Python 包 + 多架构 CUDA trellis 编码器），支持将 Hugging Face 稠密/MoE 模型量化为 .fitq 检查点，附带自校准、KL 评测与推理草稿器生成等 CLI 命令。当前推理内核仅在 NVIDIA Ampere 上完成硬件测试，Apple Silicon 为实验性，AMD/Intel/CPU 后端尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 无查找表分支解包（约 0.97 ops/weight @3-bit），直接输出 INT8 供矩阵单元计算
- 逐层细粒度混合精度（2.0–6.0 bpw，t2–t6 七种 trellis 码型 + plain8/int8row/exact）
- 自校验模型文件夹：SHA-256 摘要、签名与 config/tokenizer/LICENSE 完整性检查
- fitq CLI 提供 plan/quantize/self-calib/eval/eval-compare/drafter/verify 全流程

## 适用场景

- 将 Hugging Face 稠密或 MoE 模型量化到低比特权重以缩减体积
- 对量化结果做前向/反向 KL 与成对统计评测
- 在 NVIDIA Ampere 及更新 GPU 上部署量化后的大模型推理

## 场景标签

`模型量化` `模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L12: **FITQ** is an open, engine-agnostic, hardware-portable weight format for large dense and Mixture-of-Experts (MoE) 
> L14: This repository contains the complete **FITQ** format specification, normative C99 reference decoder and test-vecto
> L68: |**FITQ Converter (`fitq plan \|quantize \|self-calib \|eval \|eval-compare \|drafter \|verify`)**|**Released & tes

## 星数曲线

```mermaid
xychart-beta
    title "Morrowmake/fitq 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 14 --> 89
    line [20, 35, 38, 41, 45, 48, 55, 60, 64, 71, 78, 83]
```

2026-12-04 20 → 2026-12-17 83（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `67e9fbd1a1dd` · [字段定义](../../DATASET.md)*
