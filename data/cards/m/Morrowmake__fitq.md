# Morrowmake/fitq

⭐ 234 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Morrowmake/fitq) · 个人维护

**面向开发者的开放权重压缩格式与 GPU 量化工具**

包含两个部分：FITQ 2.0 开放权重格式规范（CC BY 4.0），采用分片 safetensors 存储、0.50–6.00 bpw 混合精度阶梯加 8-bit、直接 INT8 输出解码，并附 C99 参考解码器与一致性测试套件，供任意推理引擎独立读写；以及 Apache-2.0 的 fitq 参考量化器，从 Hugging Face 稠密与 MoE 模型生成 FITQ 2.0 检查点，提供基于敏感度的位宽分配、个性化校准、+0 B 修复、字节级校验与评测。需 Python 3.10+ 与 CUDA/ROCm/Metal 之一的 GPU。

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

- 开放格式规范附 C99 参考解码器与 19 向量一致性套件，CPU-only 可验证
- 编码器覆盖 NVIDIA CUDA（sm_80–sm_121）、AMD ROCm/HIP（RDNA3/4）与 Apple Silicon Metal
- 敏感度感知混合位宽分配、个性化量化与 +0 B FP32 行缩放 KL 修复
- 支持 30 个内置模型档案及标准 Hugging Face 稠密/MoE 架构

## 适用场景

- 把 Hugging Face 稠密或 MoE 模型压到 0.5–8 bpw 以适配本地显存
- 为自研推理引擎接入 FITQ 2.0 检查点格式
- 按个人代码工作流定制专家位宽分配
- 量化后做字节级校验与离线评测对比

## 场景标签

`模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: 1. **The FITQ 2.0 Weight Format (`FORMAT.md`, `check_spec_20.py`, `reader2/`, `vectors_v2/`):** An open, engine-agn
> L15: 2. **The `fitq` Quantizer (`fitq/`, `SKILL.md`, `docs/CONVERTING.md`):** Our open-source (`Apache-2.0`) reference c
> L67: - **Python 3.10+** plus one of:

## 星数曲线

```mermaid
xychart-beta
    title "Morrowmake/fitq 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 255
    line [20, 35, 38, 41, 45, 48, 55, 60, 64, 71, 78, 83, 91, 98, 100, 102, 104, 110, 119, 125, 187, 220, 234, 234]
```

2026-12-04 20 → 2026-12-29 234（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6081692c6903` · [字段定义](../../DATASET.md)*
