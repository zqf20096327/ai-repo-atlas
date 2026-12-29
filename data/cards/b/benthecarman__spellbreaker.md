# benthecarman/spellbreaker

⭐ 174 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/benthecarman/spellbreaker) · [官网](https://spellbreak.ai) · 个人维护

**给开发者用的语言模型去审查化训练与评测流水线 CLI**

以 5 个命令（baseline/harvest/train/eval/ship）组成的 CLI 工作流，对语言模型做 LoRA 微调以降低拒绝、回避与 think 道德化输出，同时用 KL 距离与 MMLU、GPQA、HarmBench、BFCL、IFEval 等多项基准检查能力保留。支持 Vast.ai/Modal 租用 GPU 编排、manifest 记录模型与数据集修订摘要，并可输出 GGUF（llama.cpp）与 NVFP4 量化版本。面向愿意自建训练运行的模型使用者。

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

- 5 命令 CLI 覆盖基线→采集→训练→评测→发布全流程
- 统一评测套件：KL 对齐、HarmBench、MMLU、GPQA、BFCL、IFEval 等
- Vast.ai/Modal 远程 GPU 编排，自动回收与导出
- llama.cpp GGUF 与 NVIDIA ModelOpt NVFP4 量化发布

## 适用场景

- 对本地部署的开源模型做去拒绝化微调
- 量化发布前对 checkpoint 做能力保留评测
- 用远程租用 GPU 完成训练与导出

## 场景标签

`微调` `模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L8: Uncensor language models—reducing refusals, deflections, and `<think>`
> L14: - **5-command CLI (`baseline`, `harvest`, `train`, `eval`, `ship`)** — an
> L43: |`spellbreaker/distill/`|On-policy harvesting (`harvest.py`, `anchors.py`, `lexical_audit.py`), adapter training (`

## 星数曲线

```mermaid
xychart-beta
    title "benthecarman/spellbreaker 星数(近 18 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 37 --> 186
    line [49, 64, 73, 78, 89, 114, 119, 122, 127, 131, 133, 154, 161, 167, 171, 172, 174, 174]
```

2026-12-10 49 → 2026-12-29 174（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `43f7db53a695` · [字段定义](../../DATASET.md)*
