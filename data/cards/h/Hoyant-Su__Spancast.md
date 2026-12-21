# Hoyant-Su/Spancast

⭐ 3 · Python · 推送 2026-12-19 · [GitHub](https://github.com/Hoyant-Su/Spancast) · [官网](https://hoyant-su.github.io/Spancast/) · 个人维护

**为多款目标 LLM 提供推测解码加速的非 Transformer 草稿架构**

Spancast 是用于推测解码的原生非 Transformer 草稿架构，在纯文本上以独立草稿词表运行，无需针对目标模型微调即可为 15 个模型家族的 17 个目标 LLM（3B–32B）加速。关键机制包括分组状态通道（GSC）、空键注意力与掩码并行树解码；Phase 1 提供基于 vLLM 的独立推理引擎、融合 Triton/CUDA 内核、Rust 树验证宿主、17 个目标模型配置与 18 个基准套件，配套 run_inference.sh 评估入口。Phase 3 训练管线尚未完成（roadmap 未勾选）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 免目标微调的零样本迁移：覆盖 17 个目标模型、18 个基准
- GSC + 空键注意力 + 掩码并行树解码三项架构机制
- 独立 vLLM 推理引擎与融合 Triton/CUDA 内核、Rust 树验证宿主
- 预训练权重（step_72000.pt）与草稿 BPE tokenizer 已在 Hugging Face 发布

## 适用场景

- 为本地部署的目标 LLM 推理加速推测解码
- 在 18 个代码与通用 QA 基准上评估推测解码接受率与时延
- 复用其 vLLM 推理引擎与树验证宿主做解码研究

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **Spancast** is a native non-Transformer draft architecture for speculative decoding. Operating over plain text wit
> L23: - [x] **Phase 1 — Inference & Evaluation Suite**: Standalone vLLM inference engine, fused Triton/CUDA kernels, Rust

## 星数曲线

```mermaid
xychart-beta
    title "Hoyant-Su/Spancast 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cd1232afcc9c` · [字段定义](../../DATASET.md)*
