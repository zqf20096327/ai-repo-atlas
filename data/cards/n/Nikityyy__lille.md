# Nikityyy/lille

⭐ 79 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Nikityyy/lille) · [官网](https://huggingface.co/Nikity/lille-130m-instruct) · 个人维护

**130M 参数开源小语言模型，附训练/微调全流程脚本**

从零训练的 1.27 亿参数 Transformer 解码器语言模型，含 Base（FineWeb-Edu 预训练）与 Instruct（Kyoto-Corpus 微调）两个版本，架构采用 GQA、RoPE、RMSNorm，上下文 512 token。仓库提供预训练与微调脚本、数据准备脚本（Hugging Face 数据流式转 npz）、自定义 Hastings 分词器与 Sophia-Triton 优化器引用。使用途径包括 LM Studio 下载 GGUF、simpleai-sdk（Hugging Face/ONNX 后端）及 transformers 库。作者自评在工业诊断基准上处于猜测水平。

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

- 提供 Base 与 Instruct 两个版本及预训练/微调复现脚本
- 自定义 Hastings 分词器与内存高效 Sophia-Triton 优化器
- 支持 LM Studio GGUF、simpleai-sdk、transformers 三种使用方式
- 上下文长度 512 token，bfloat16 精度

## 适用场景

- 作为小规模模型本地运行做文本补全与指令对话
- 在单张消费级 GPU 上复现小模型预训练流程
- 用自有指令数据微调一个语言模型

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L9: **Lille** is a 130-million-parameter language model built from the ground up as a core component of a completely ope
> L143: python train.py

## 星数曲线

```mermaid
xychart-beta
    title "Nikityyy/lille 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 78 --> 80
    line [79, 79]
```

2026-12-27 79 → 2026-12-31 79（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ec731ba7f9a3` · [字段定义](../../DATASET.md)*
