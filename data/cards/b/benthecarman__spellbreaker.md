# benthecarman/spellbreaker

⭐ 183 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/benthecarman/spellbreaker) · [官网](https://spellbreak.ai) · 个人维护

**对开源语言模型做去审查微调与评测的 CLI 工作流**

spellbreaker 提供五命令 CLI（baseline/harvest/train/eval/ship）端到端工作流：通过 on-policy 采集与 LoRA 适配器训练降低模型拒答、回避与 think 道德说教，同时用 held-out 评测套件（audn、HarmBench、MMLU、GPQA、BFCL、KL 等）保留能力核对，支持 Vast.ai/Modal 租用 GPU 编排、清单化可复现记录，以及 llama.cpp GGUF 与 NVIDIA NVFP4 量化发布。面向自行微调语言模型的研究者与工程师；评测数据集置于私有仓库以保持 held-out 无污染。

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

- 五命令 CLI 覆盖 baseline→harvest→train→eval→ship 全流程
- 统一评测套件：KL、audn、HarmBench-320、MMLU、GPQA、BFCL v4、RULER、AgentDojo 等
- Vast.ai / Modal 远程 GPU 编排，自动回收与导出下载
- GGUF（llama.cpp）与 NVFP4（ModelOpt）量化及受保护权重量化选项

## 适用场景

- 微调模型降低拒答同时用 held-out 套件核对能力保留
- 在租用 GPU 上复现完整的去审查训练与评测实验
- 发布 GGUF / NVFP4 量化版本并通过 llama-server 或 vLLM 验证

## 场景标签

`微调` `模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L14: - **5-command CLI (`baseline`, `harvest`, `train`, `eval`, `ship`)** — an
> L23: - **`remote`** — drives rented GPUs (Vast.ai, or Modal via `--provider modal`)

## 星数曲线

```mermaid
xychart-beta
    title "benthecarman/spellbreaker 星数(近 21 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 36 --> 194
    line [49, 64, 73, 78, 89, 114, 119, 122, 127, 131, 133, 154, 161, 167, 171, 172, 174, 177, 179, 181, 181]
```

2026-12-10 49 → 2027-01-02 181（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d978ad20fc6e` · [字段定义](../../DATASET.md)*
