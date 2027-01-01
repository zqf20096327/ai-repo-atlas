# Morrowmake/fitq

⭐ 258 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Morrowmake/fitq) · 组织维护

**面向推理开发者的开放模型量化格式与跨平台量化器**

包含两部分：FITQ 2.0 权重格式规范（CC BY 4.0，分片 safetensors、0.50–6.00 bpw + 8-bit、C99 参考解码器与一致性校验脚本）与 Apache-2.0 的 fitq 量化器，从 Hugging Face dense/MoE 模型生成 FITQ 2.0 检查点。量化器提供 Fisher 敏感度混合位宽分配、CUDA/ROCm/Metal 三平台编码内核、个性化校准、+0 B 事后修复、崩溃恢复与确定性评测；需 Python 3.10+ 及对应 GPU 工具链。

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

- 开放格式规范：分片 safetensors、0.50–6.00 bpw 阶梯、每张量 SHA-256 校验，第三方引擎可独立读写
- 直接解码为 INT8 输出，配合 Hadamard 旋转的 block-128 动态 A8 激活
- 覆盖 NVIDIA CUDA (sm_80–sm_121)、AMD ROCm/HIP (RDNA3/RDNA4)、Apple Silicon Metal 的编码内核
- 31 个内置模型配置与 12+ 模型家族插件，支持 llama/qwen/deepseek/mixtral 等架构

## 适用场景

- 把 Hugging Face dense/MoE 模型压缩到目标显存尺寸（--bpw/--size）
- 为自研推理引擎对接 FITQ 2.0 格式做 bring-up 与一致性校验
- 按个人项目代码与工作流定制校准（--personalize）
- 量化后保持质量：+0 B 行缩放 KL 修复与 eval-compare 对比评测

## 场景标签

`模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: This repository contains **two distinct but complementary projects**:
> L14: 1. **The FITQ 2.0 Weight Format (`FORMAT.md`, `check_spec_20.py`, `reader2/`, `vectors_v2/`):** An open, engine-agn
> L15: 2. **The `fitq` Quantizer (`fitq/`, `SKILL.md`, `docs/CONVERTING.md`):** Our open-source (`Apache-2.0`) reference c
> L55: The `fitq` package is our reference converter for creating, verifying, and evaluating FITQ 2.0 checkpoints. Because

## 星数曲线

```mermaid
xychart-beta
    title "Morrowmake/fitq 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 281
    line [20, 35, 38, 41, 45, 48, 55, 60, 64, 71, 78, 83, 91, 98, 100, 102, 104, 110, 119, 125, 187, 220, 234, 248, 254, 258]
```

2026-12-04 20 → 2027-01-01 258（+238）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0a2e4b638516` · [字段定义](../../DATASET.md)*
