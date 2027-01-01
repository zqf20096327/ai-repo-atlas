# RavenscarAI/WholeChip

⭐ 18 · Swift · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/RavenscarAI/WholeChip) · [官网](https://ravenscar.ai/wholechip) · 组织维护

**Apple M6 上利用 FP8 GPU 与神经引擎的 Swift LLM 训练引擎**

零依赖的 Swift/Metal 4.1 引擎与 macOS 应用，面向 Apple M6 芯片，调用 GPU 上的 FP8 (E4M3) 数学单元与 16 核神经引擎训练小型 LLM，并提供 ANE 教师与 GPU 学生流水线蒸馏、神经引擎硬件探针文档、检查点保存/恢复与 FP16 自动回退。附带可选 Python/MLX 30B 推理 runner。仓库内提交全部基准脚本与原始日志，平台限定 macOS Apple Silicon（README 验证环境为 16 GB M6）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖 Swift Metal 4.1 FP8 (E4M3) NAX 训练路径，含 FlashAttention-2 与 BF16 梯度/AdamW
- ANE 教师与 FP8 GPU 学生流水线蒸馏（--mode gpu|ane|hybrid|qlora|distill）
- CPU 验证的 M6 神经引擎硬件探针发现文档
- 无硬件 FP8 加速时自动回退 FP16，检查点保存/恢复

## 适用场景

- 在 16 GB Apple M6 Mac 上训练小型 LLM
- 在神经引擎与 GPU 上做教师-学生蒸馏实验
- 查阅 M6 神经引擎在 macOS 27.2.1 下的可用/失效行为

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L9: **WholeChip** (built by **Barnaby Carter-Scofield & Jo Fletcher**, Founders of **Ravenscar AI**) is a native, zero-d
> L87: - **`HybridEngine`:** Native runtime-compiled Metal 4.1 (`0x40001`) FP8 `E4M3` NAX + Direct-Device FlashAttention-2
> L17: 1. **Zero-Dependency Swift Metal 4.1 FP8 (`E4M3`) NAX + Direct-Device FlashAttention-2 Training (`2.09×–2.40×` Comp

## 星数曲线

```mermaid
xychart-beta
    title "RavenscarAI/WholeChip 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 11 --> 19
    line [12, 18, 18]
```

2026-12-28 12 → 2027-01-01 18（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b0636e35c210` · [字段定义](../../DATASET.md)*
