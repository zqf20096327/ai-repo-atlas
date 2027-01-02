# Morrowmake/fitq

⭐ 262 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Morrowmake/fitq) · 组织维护

**面向推理部署的开放模型量化权重格式与多后端量化器**

包含两个互补项目：FITQ 2.0 开放权重格式规范（CC BY 4.0，基于分片 safetensors，覆盖 0.50–6.00 bpw 加 8-bit，附 C99 参考解码器与一致性测试套件），以及 Apache-2.0 的 fitq 参考量化器，可将 Hugging Face 稠密与 MoE 模型转换为该格式。量化器提供基于 Fisher 敏感度的逐层混合位宽分配、面向个人工作流的个性化量化、+0 B 行尺度蒸馏修复、字节级验证与确定性评测，编码内核覆盖 CUDA、ROCm/HIP 与 Apple Silicon Metal。需要 Python 3.10+ 及三种 GPU 后端之一。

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

- 开放格式规范与量化器解耦，第三方引擎可独立读写 FITQ 2.0 检查点
- 低指令数查表-free 权重解码与直接 INT8 输出路径
- Fisher 敏感度混合位宽分配与 --personalize 个性化量化
- fitq heal 不增加字节的后量化 KL 蒸馏修复

## 适用场景

- 把 Hugging Face 稠密/MoE 模型量化到 0.5–8 bpw 以适配本地显存
- 为自研推理引擎做新格式接入与一致性验证
- 按自己的代码与会话数据做个性化量化校准

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L14: 1. **The FITQ 2.0 Weight Format (`FORMAT.md`, `check_spec_20.py`, `reader2/`, `vectors_v2/`):** An open, engine-agn
> L15: 2. **The `fitq` Quantizer (`fitq/`, `SKILL.md`, `docs/CONVERTING.md`):** Our open-source (`Apache-2.0`) reference c
> L55: The `fitq` package is our reference converter for creating, verifying, and evaluating FITQ 2.0 checkpoints. Because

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1dd4f16c2536` · [字段定义](../../DATASET.md)*
