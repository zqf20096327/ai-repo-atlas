# Morrowmake/fitq

⭐ 258 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Morrowmake/fitq) · 组织维护

**为 LLM 权重量化提供开放格式规范与跨平台参考量化器**

仓库包含两个互补部分：FITQ 2.0 开放权重格式规范（CC BY 4.0），基于 sharded safetensors，覆盖 0.50–6.00 bpw 加 8-bit 梯度，提供 C99 参考解码器与一致性校验套件，任何推理引擎可独立读写；以及 Apache-2.0 的 fitq 参考量化器，从 Hugging Face 稠密与 MoE 模型生成检查点，特性包括 Fisher 敏感度混合位宽分配、个性化量化、+0 B KL 蒸馏修复、加密断点续跑与确定性评测。运行需 Python 3.10+ 及 CUDA、ROCm/HIP 或 Apple Silicon Metal 之一。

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

- 开放格式规范（CC BY 4.0）+ 参考量化器（Apache-2.0）解耦，引擎可独立实现
- 低指令数、无查找表的 trellis 权重解码，并支持直接 INT8 矩阵单元输出
- 量化器支持 CUDA（sm_80–sm_121）、ROCm/HIP（RDNA3/4）与 Apple Metal MPS 三后端
- 提供敏感度位宽分配、个性化量化与 +0 B 行缩放 KL 修复

## 适用场景

- 把 Hugging Face 稠密或 MoE 模型压缩到低 bpw 检查点
- 为推理引擎接入 FITQ 2.0 格式做解码器开发与一致性验证
- 针对特定代码/工作流校准集做个性化模型量化

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L14: 1. **The FITQ 2.0 Weight Format (`FORMAT.md`, `check_spec_20.py`, `reader2/`, `vectors_v2/`):** An open, engine-agn
> L15: 2. **The `fitq` Quantizer (`fitq/`, `SKILL.md`, `docs/CONVERTING.md`):** Our open-source (`Apache-2.0`) reference c
> L53: ## The `fitq` Quantizer

## 星数曲线

```mermaid
xychart-beta
    title "Morrowmake/fitq 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 281
    line [20, 35, 38, 41, 45, 48, 55, 60, 64, 71, 78, 83, 91, 98, 100, 102, 104, 110, 119, 125, 187, 220, 234, 248, 254, 258, 258]
```

2026-12-04 20 → 2027-01-02 258（+238）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3281709f9d37` · [字段定义](../../DATASET.md)*
