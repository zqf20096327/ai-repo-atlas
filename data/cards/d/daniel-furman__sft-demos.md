# daniel-furman/sft-demos

⭐ 79 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/daniel-furman/sft-demos) · [官网](https://huggingface.co/dfurman) · 个人维护

**LLM 微调示例集：展示对话与指令跟随模型的 SFT/ORPO 训练与评测**

收录多个开源 LLM（Llama 3、Qwen、Mixtral 等）的微调演示，按基础模型组织训练运行（LoRA/ORPO），附 Open LLM Leaderboard 评测结果表，并提供基于 transformers 的推理示例代码（含输入输出对照）。另含与 RunPod 合作的 B300 与 H100 GPU 训练基准数据（吞吐、耗时、成本对比）。推理部分要求 GPU 集群，环境为 Python 3.12+ 的 venv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个开源 LLM 的 ORPO/LoRA 微调训练运行示例
- Open LLM Leaderboard 评测指标表（MMLU-PRO、IFEval 等）
- transformers 推理代码与三组输入输出对照示例
- B300 与 H100 SXM 的训练吞吐与成本基准

## 适用场景

- 参考他人微调流程训练自己的对话/指令模型
- 查看开源微调模型在公开榜单上的评测数据
- 在 GPU 云上复现模型训练与推理

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: This repo shows how to fine-tune large language models (LLMs) like
> L45: *Note*: See `_peft` for training runs, as organized by base model.
> L58: *Note*: See `_eval` for evaluation runs.

## 星数曲线

```mermaid
xychart-beta
    title "daniel-furman/sft-demos 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 78 --> 80
    line [79, 79]
```

2026-12-16 79 → 2026-12-17 79（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `48bd83d5b579` · [字段定义](../../DATASET.md)*
