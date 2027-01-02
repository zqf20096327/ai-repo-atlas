# OpenNMT/OpenNMT-py

⭐ 7,022 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/OpenNMT/OpenNMT-py) · [官网](https://opennmt.net/) · 组织维护

**给研究者的开源神经机器翻译与 LLM 微调框架**

OpenNMT 项目的 PyTorch 实现，MIT 许可的神经机器翻译框架，支持翻译、语言建模、摘要等 NLP 任务的实验与训练。提供 Llama/Mistral/Falcon/MPT 等 LLM 转换器、8/4bit 量化与 LoRA 微调、张量并行推理，可用 CTranslate2 加速推理。通过 pip、源码或官方 Docker 镜像安装，依赖 Python ≥3.8 与 PyTorch ≥2.0。README 声明该项目已不再积极维护，后续功能由新项目 Eole 承接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Llama、Mistral、Falcon、MPT-7B、Redpajama 等 LLM 转换器
- 支持 8bit/4bit 量化与 LoRA 适配器，单张 24GB RTX 可微调 7B/13B 模型
- 训练与推理支持张量并行，可用 CTranslate2 加速推理
- 提供 REST Server 与 Streamlit Web 界面教程

## 适用场景

- 训练与微调自己的神经机器翻译系统
- 在有限显存下对 7B/13B LLM 做量化微调
- 复现 WMT17 en-de 等论文实验
- 搭建 NMT/LLM 推理 REST 服务

## 场景标签

`微调` `模型量化` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L18: OpenNMT-py is the PyTorch version of the OpenNMT project, an open-source (MIT) neural machine translation (and beyo
> L37: * LLM support with converters for: Llama (+ Mistral), OpenLlama, Redpajama, MPT-7B, Falcon.

## 星数曲线

```mermaid
xychart-beta
    title "OpenNMT/OpenNMT-py 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 7020 --> 7023
    line [7022, 7021, 7022, 7022]
```

2026-12-24 7,022 → 2027-01-02 7,022（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c1aa7f4285ad` · [字段定义](../../DATASET.md)*
