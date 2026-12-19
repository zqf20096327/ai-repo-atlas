# daniel-furman/sft-demos

⭐ 79 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/daniel-furman/sft-demos) · [官网](https://huggingface.co/dfurman) · 个人维护

**LLM 微调示例集：ORPO/SFT 训练与推理演示**

该仓库展示如何对 Llama、Qwen 等开源大语言模型做微调（含 ORPO 与 LoRA 适配器），覆盖训练记录（_peft）、评测（_eval，含 Open LLM Leaderboard 指标）与 transformers 推理示例。面向希望微调开源 LLM 的开发者/研究者。包含 RunPod 上 B300 与 H100 训练 Qwen4 的对比基准与成本数据；推理示例要求 GPU 集群。环境通过 venv 与 requirements.txt 搭建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Qwen4/Llama-3 等模型的 ORPO 微调脚本与 LoRA 适配器产物
- RunPod 上 B300 与 H100 SXM 的微调吞吐/成本对比数据
- 附 transformers 推理代码示例与输出结果
- _peft 与 _eval 目录分别整理训练与评测记录

## 适用场景

- 我想参考微调脚本来训练自己的对话模型
- 我需要在租用 GPU 上跑 ORPO 偏好优化并对比成本
- 我想查看微调后模型在公开榜单上的评测结果

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: This repo shows how to fine-tune large language models (LLMs) like
> L12: for chat, instruction following and multi-turn conversations.
> L66: An example:

## 星数曲线

```mermaid
xychart-beta
    title "daniel-furman/sft-demos 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 78 --> 80
    line [79, 79]
```

2026-12-16 79 → 2026-12-19 79（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d88beb5150a1` · [字段定义](../../DATASET.md)*
