# modelscope/ms-swift

⭐ 16,221 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/modelscope/ms-swift) · [官网](https://swift.readthedocs.io/zh-cn/latest/) · 中文 README

**ModelScope 社区的大模型与多模态模型微调部署框架**

ms-swift 是 ModelScope 社区提供的大模型与多模态大模型训练框架，覆盖预训练、微调、人类对齐、推理、评测、量化与部署全流程。支持 600+ 纯文本模型与 400+ 多模态模型，内置 LoRA/QLoRA 等轻量训练方法、Megatron 并行与 GRPO 系列强化学习算法，内置 150+ 数据集并提供 Web-UI。通过 pip 或源码安装，运行环境要求 Python ≥3.10 与 torch ≥2.0。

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

- 支持 600+ 文本模型与 400+ 多模态模型的训练到部署全流程
- 内置 GRPO、DAPO、GSPO 等强化学习算法与 DPO/KTO 等偏好学习算法
- 支持 Megatron TP/PP/CP/EP 并行、DeepSpeed ZeRO、FSDP 分布式训练
- 提供 Web-UI 完成训练、推理、评测与量化

## 适用场景

- 对自己的数据集做 LoRA 或全参数微调
- 训练 Embedding/Reranker 或序列分类模型
- 用 GRPO 系列算法做强化学习对齐
- 对训练好的模型量化并加速部署

## 场景标签

`微调` `强化学习` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L23: 🍲 **ms-swift** is a large model and multimodal large model fine-tuning and deployment framework provided by the Mod
> L25: 🍔 In addition, ms-swift integrates the latest training technologies, including Megatron parallelism techniques such
> L41: - **Full-Pipeline Capabilities**: Covers the entire workflow of training, inference, evaluation, quantization, and 

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/ms-swift 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 15900 --> 16250
    line [16003, 16007, 15929, 16057, 16080, 16090, 16095, 16101, 16104, 16105, 16115, 16118, 16125, 16131, 16136, 16138, 16142, 16151, 16172, 16181, 16187, 16191, 16190, 16199, 16213, 16221]
```

2026-11-01 16,003 → 2026-12-04 16,221（+218）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `cfd350a927a0` · [字段定义](../../DATASET.md)*
