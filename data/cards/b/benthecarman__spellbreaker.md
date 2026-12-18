# benthecarman/spellbreaker

⭐ 122 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/benthecarman/spellbreaker) · [官网](https://spellbreak.ai) · 个人维护

**开源权重 LLM 去审查流水线与留出评测套件**

面向开源权重语言模型的流水线工具：通过 attention-only LoRA 蒸馏（Zero-SFT Bounded-IPO）移除模型拒绝与回避行为，同时以 KL 距离约束保持原有能力。提供 harvest/train/screen/qualify/merge 可组合 CLI，内置 HarmBench、MMLU、GPQA、RULER 等多项评测，支持 Vast.ai/Modal 租用 GPU 编排，输出可复现 manifest。评测数据集保存在独立私有仓库以保证留出集不受污染。需要自行提供模型权重与 GPU 资源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五步可组合 CLI：harvest→train→screen→qualify→merge
- attention-only LoRA 蒸馏，MoE 专家权重保持字节不变
- 多基准评测套件（HarmBench/MMLU/GPQA/RULER/BFCL 等）与 McNemar 显著性比较
- Vast.ai/Modal 远程 GPU 编排，自动回收与导出

## 适用场景

- 对开源权重模型做去审查训练并留存可复现记录
- 训练后用留出评测集量化拒绝行为与能力保持情况
- 生成并质量验证 GGUF/NVFP4/EXL3 量化发布版本
- 通过 Web UI 审核剩余拒绝样本是否保留

## 场景标签

`模型评测` `微调` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L15: - **Composable CLI (`harvest`, `train`, `screen`, `qualify`, `merge`)** — the
> L18: - **Unified eval suite (`screen` & `qualify`)** — exact KL vs. base,
> L25: - **`remote`** — drives rented GPUs (Vast.ai, or Modal via `--provider modal`)

## 星数曲线

```mermaid
xychart-beta
    title "benthecarman/spellbreaker 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 42 --> 129
    line [49, 64, 73, 78, 89, 114, 119, 122]
```

2026-12-10 49 → 2026-12-18 122（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b66483a03179` · [字段定义](../../DATASET.md)*
