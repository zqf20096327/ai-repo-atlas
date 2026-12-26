# benthecarman/spellbreaker

⭐ 171 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/benthecarman/spellbreaker) · [官网](https://spellbreak.ai) · 个人维护

**去审查化语言模型工具：降低拒答同时保留能力**

提供 5 命令 CLI（baseline/harvest/train/eval/ship）的语言模型去审查工作流：从基座模型采集数据、训练 LoRA 适配器以减少拒答与说教，并以 held-out 评测集（audn、HarmBench、MMLU、GPQA、BFCL 等）验证能力保留与 KL 偏移。支持 Vast.ai/Modal 租用 GPU 的远程编排，manifests 记录模型/数据集修订与指标，另提供 llama.cpp GGUF 与 NVIDIA NVFP4 量化发布与人工审计 Web UI。面向本地运行开源模型的研究者与模型发布者。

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

- 5 命令 CLI 覆盖 baseline→harvest→train→eval→ship 全流程
- 多套评测探针：audn、HarmBench-320、CyberSecEval 4、MMLU、GPQA Diamond、RULER v2、IFEval 等
- Vast.ai / Modal 租用 GPU 的远程编排与自动回收
- GGUF（llama.cpp）与 NVFP4（ModelOpt）量化及人工审计 Web UI

## 适用场景

- 微调模型降低拒答率并用 held-out 评测验证效果
- 对修改后的模型做量化并发布 GGUF/NVFP4 版本
- 租用远程 GPU 运行训练与评测管线

## 场景标签

`微调` `模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L14: - **5-command CLI (`baseline`, `harvest`, `train`, `eval`, `ship`)** — an
> L43: |`spellbreaker/distill/`|On-policy harvesting (`harvest.py`, `anchors.py`, `lexical_audit.py`), adapter training (`

## 星数曲线

```mermaid
xychart-beta
    title "benthecarman/spellbreaker 星数(近 15 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 37 --> 183
    line [49, 64, 73, 78, 89, 114, 119, 122, 127, 131, 133, 154, 161, 167, 171]
```

2026-12-10 49 → 2026-12-26 171（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `386cbe327359` · [字段定义](../../DATASET.md)*
