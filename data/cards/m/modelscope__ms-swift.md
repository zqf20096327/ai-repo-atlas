# modelscope/ms-swift

⭐ 16,263 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/modelscope/ms-swift) · [官网](https://swift.readthedocs.io/zh-cn/latest/) · 组织维护 · 中文 README

**大模型与多模态模型的微调训练部署框架**

ModelScope 社区提供的大模型/多模态大模型微调与部署框架，覆盖预训练、微调（LoRA/QLoRA/全参数）、人类对齐（DPO/KTO 等）、GRPO 族强化学习、推理、评测、量化与部署全流程。集成 Megatron 并行（TP/PP/EP 等）、DeepSpeed/FSDP 分布式训练，支持 600+ 纯文本与 400+ 多模态模型，内置 150+ 数据集，提供 Web-UI。以 pip 包形式安装，要求 Python ≥3.10。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 42,235 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 安装:pypi 包 `ms-swift` 月下载 49,651

## 能力要点

- 覆盖训练、推理、评测、量化、部署的全流程管线
- 内置 GRPO/DAPO/GSPO 等 GRPO 族强化学习算法
- Megatron TP/PP/CP/EP 并行与 DeepSpeed ZeRO/FSDP 分布式训练
- 支持 NVIDIA/AMD GPU、昇腾 NPU、摩尔线程 GPU、Apple MPS 与 CPU

## 适用场景

- 对开源 LLM/多模态模型做 LoRA 或全参数微调
- 用 GRPO 族算法做强化学习对齐训练
- 量化导出模型并用 vLLM/SGLang 加速部署
- 通过 Web-UI 完成训练到评测的完整流程

## 场景标签

`模型评测` `微调` `模型量化` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L23: 🍲 **ms-swift** is a large model and multimodal large model fine-tuning and deployment framework provided by the Mod
> L41: - **Full-Pipeline Capabilities**: Covers the entire workflow of training, inference, evaluation, quantization, and 

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/ms-swift 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 16038 --> 16267
    line [16057, 16080, 16090, 16095, 16101, 16104, 16105, 16115, 16118, 16125, 16131, 16136, 16138, 16142, 16151, 16172, 16181, 16187, 16191, 16190, 16199, 16213, 16221, 16236, 16242, 16248, 16248]
```

2026-11-08 16,057 → 2026-12-08 16,248（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `377edfb98eac` · [字段定义](../../DATASET.md)*
