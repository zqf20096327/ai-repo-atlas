# OpenBMB/ParamMute

⭐ 66 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/OpenBMB/ParamMute) · [官网](https://passionate11.github.io/ParamMute-project-page/) · 组织维护 · 中文 README

**研究者的 RAG 知识冲突方法与评测基准工具包**

NeurIPS 2025 论文的官方实现：ParamMute 通过抑制中深层 FFN 激活并结合知识增强适配训练，使 RAG 模型更遵循检索证据；同时发布 CoFaithfulQA 基准（6 子集 8,529 条自然知识冲突样本）。提供三种入口：零 GPU 纯标准库评测器 parammute-eval、基于标准 transformers 的 5 行 Hook FFN 抑制、以及完整两阶段流水线（识别 UA-FFN→评测→微调），并附带 Colab notebook 与 HF Space。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- parammute-eval 零 GPU、纯标准库即可完成 CoFaithfulQA 评测
- parammute.hooks 在原生 transformers>=4.43 上做逐比特等价的 FFN 抑制 Hook
- 支持 LLaMA3/Qwen2.5/Gemma/Mistral 的预设层配置与识别→评测→调优脚本
- CoFaithfulQA 数据集提供 HF/ModelScope/Kaggle/Zenodo 多渠道发布

## 适用场景

- 评测 RAG 系统在自然知识冲突下的上下文忠实度
- 对自有模型预测按论文协议打分（ConR/MemR/MR）
- 复现 FFN 抑制方法或在新模型上定位 UA-FFN 层

## 场景标签

`模型评测` `RAG` `微调` · 领域:评测与运维

## 证据(README 行号)

> L61: - **机理定位与方法**：模型在 RAG 中忽略检索证据、固守参数记忆时，部分中深层 FFN 呈现异常过激活（以 LLaMA-3-8B-Instruct 为例集中于第 **19–26 层**，约 **60%–85%** 相对深度
> L95: `parammute-eval` enforces strict `newline="\n"` JSONL parsing (preserving embedded `U+0085` NEL in `TriviaQA-web_kc
> L116: |**Zero-GPU CoFaithfulQA Scorer**|CPU only (stdlib)|`pip install --no-deps -e .`|`parammute-eval --input data/CoCo

## 星数曲线

```mermaid
xychart-beta
    title "OpenBMB/ParamMute 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-12-04 64 → 2027-01-02 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b5eedb3cc189` · [字段定义](../../DATASET.md)*
