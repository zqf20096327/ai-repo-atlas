# benthecarman/spellbreaker

⭐ 161 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/benthecarman/spellbreaker) · [官网](https://spellbreak.ai) · 个人维护

**为开发者提供语言模型去审查微调与评测的 CLI 工作流**

以 5 个命令（baseline/harvest/train/eval/ship）组成端到端工作流，对语言模型进行去审查化处理：在降低拒答、回避与思考段道德化的同时保持能力。提供统一评测套件（KL、audn、HarmBench、MMLU、BFCL、IFEval 等）、held-out 评测数据、Vast.ai/Modal 远程 GPU 编排、GGUF/NVFP4/EXL3 量化构建与人工审计 Web UI，全部配置集中在一个 TOML 文件，manifest 记录可复现的模型/数据修订与指标。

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

- 5 命令 CLI 覆盖基线、数据采集、训练、评测、发布全流程
- 统一评测套件含 KL、audn、HarmBench、MMLU、GPQA、BFCL 等多个基准
- 支持 Vast.ai 与 Modal 远程 GPU 编排及自动回收
- 支持 GGUF/NVFP4/EXL3 量化构建与量化后资格评测

## 适用场景

- 对开源模型做去审查化微调并验证能力未下降
- 用多基准套件系统评测模型检查点
- 租用远程 GPU 训练并导出量化模型发布

## 场景标签

`微调` `模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L14: - **5-command CLI (`baseline`, `harvest`, `train`, `eval`, `ship`)** — an
> L23: - **`remote`** — drives rented GPUs (Vast.ai, or Modal via `--provider modal`)
> L39: |`spellbreaker/models.py`|Centralized model-family registry (thinking/tool specs, vLLM serving recipes, weight maps

## 星数曲线

```mermaid
xychart-beta
    title "benthecarman/spellbreaker 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 38 --> 172
    line [49, 64, 73, 78, 89, 114, 119, 122, 127, 131, 133, 154, 161]
```

2026-12-10 49 → 2026-12-24 161（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `59546b6b7b22` · [字段定义](../../DATASET.md)*
