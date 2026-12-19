# benthecarman/spellbreaker

⭐ 122 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/benthecarman/spellbreaker) · [官网](https://spellbreak.ai) · 个人维护

**开源权重 LLM 去审查与留出集评测流水线工具**

面向开源权重大模型的流水线工具：通过 attention-only LoRA 蒸馏（Zero-SFT Bounded-IPO）移除模型拒答与回避行为，再用 held-out 评测套件验证能力保留。提供 harvest/train/screen/qualify/merge 等组合式 CLI 命令，内置 KL 对比、多基准评测（HarmBench、MMLU、GPQA 等）、远程 GPU 编排（Vast.ai/Modal）、GGUF/NVFP4/EXL3 量化与可复现 manifest 记录。配置集中于单个 gitignored toml 文件。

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

- 组合式 CLI：harvest/train/screen/qualify/merge 各步骤独立可检查
- 多基准评测套件：KL 对齐、HarmBench、MMLU、GPQA、BFCL、AgentDojo 等
- Vast.ai/Modal 租用 GPU 远程编排，自动回收与导出
- GGUF/NVFP4/EXL3 量化发布与审计 Web UI

## 适用场景

- 对开源权重模型做去拒答训练并量化发布
- 用留出数据集评估微调后模型的能力保留与安全行为
- 租用云端 GPU 跑完整训练-评测流程

## 场景标签

`模型评测` `微调` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L8: A pipeline for uncensoring language models—removing refusals and deflections
> L15: - **Composable CLI (`harvest`, `train`, `screen`, `qualify`, `merge`)** — the

## 星数曲线

```mermaid
xychart-beta
    title "benthecarman/spellbreaker 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 42 --> 129
    line [49, 64, 73, 78, 89, 114, 119, 122, 122]
```

2026-12-10 49 → 2026-12-19 122（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1b83cea00804` · [字段定义](../../DATASET.md)*
