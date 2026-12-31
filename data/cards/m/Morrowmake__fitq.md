# Morrowmake/fitq

⭐ 254 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Morrowmake/fitq) · 组织维护

**开源 trellis 权重量化格式与 CUDA/ROCm/Metal 量化器**

仓库包含两部分：FITQ 2.0 开放权重格式规范（CC BY 4.0，基于分片 safetensors，0.50–6.00 bpw 加 8-bit，支持免查找表的低指令数解码与直接 INT8 输出）及配套一致性检查套件；以及 Apache-2.0 的 fitq 参考量化器，从 Hugging Face dense 与 MoE 模型生成 FITQ 2.0 检查点，提供敏感度感知位宽分配、个性化量化、+0 B 修复、加密断点续跑与确定性评估。面向需要在 NVIDIA CUDA、AMD ROCm/HIP 与 Apple Silicon Metal 上压缩模型的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 开放格式规范与参考量化器解耦，任何推理引擎可独立读写 FITQ 2.0 检查点
- 支持 0.50–8.0 bpw 混合精度阶梯与直接 INT8 矩阵单元输出
- 跨 CUDA（sm_80–sm_121）、ROCm/HIP、Apple Silicon Metal 的 trellis 编码器
- 支持标准 Hugging Face dense 与 MoE 模型，内置 31 个模型 profile 与插件

## 适用场景

- 把本地 Hugging Face 模型量化到目标显存大小以便推理
- 为自研推理引擎接入 FITQ 2.0 格式做一致性验证
- 按个人代码/工作流定制专家分配的个性化量化
- 量化后做零显存增量的 KL 蒸馏修复以保持质量

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L14: 1. **The FITQ 2.0 Weight Format (`FORMAT.md`, `check_spec_20.py`, `reader2/`, `vectors_v2/`):** An open, engine-agn
> L15: 2. **The `fitq` Quantizer (`fitq/`, `SKILL.md`, `docs/CONVERTING.md`):** Our open-source (`Apache-2.0`) reference c
> L59: - **Block error-feedback LDLQ rounding across CUDA, ROCm & Metal:** Zero-spill fused trellis encoders (`V16`/`V8`/`

## 星数曲线

```mermaid
xychart-beta
    title "Morrowmake/fitq 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 277
    line [20, 35, 38, 41, 45, 48, 55, 60, 64, 71, 78, 83, 91, 98, 100, 102, 104, 110, 119, 125, 187, 220, 234, 248, 254]
```

2026-12-04 20 → 2026-12-31 254（+234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fd9345038d66` · [字段定义](../../DATASET.md)*
