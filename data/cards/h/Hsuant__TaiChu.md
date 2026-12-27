# Hsuant/TaiChu

⭐ 18 · Python · NOASSERTION · 推送 2026-11-18 · [GitHub](https://github.com/Hsuant/TaiChu) · [官网](https://blog.devnest.top) · 个人维护 · 中文 README

**从Tokenizer到预训练的小语言模型全流程训练工程**

TaiChu（太初）是一个开源小语言模型工程项目，面向研究、教学与工程验证，不封装现成大模型 API，将 Byte-level BPE Tokenizer、Decoder-only Transformer、数据清洗去重、Parquet 存储、预训练、检查点恢复、评估与推理逐一拆开实现。提供 80M/150M/190M 三档 Dense 配置，当前完成 80M 一次公开预训练实验与可恢复的 SFT 训练路径，尚无经过验证的 SFT 公开权重，DPO、RLHF 与 Agent 训练未实现，亦无下游 Benchmark 结果。从源码克隆安装，需 Python 3.10+ 与 PyTorch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Byte-level BPE Tokenizer：NFC、数字拆分、Chat Template、Hugging Face 兼容导出
- 完整可恢复训练状态：模型、优化器、调度器、Scaler、RNG 与数据位置一并保存
- 数据管线：文档级清洗、精确/MinHash-LSH 近重复去重、Parquet 分片流式读取
- 推理入口含续写探针、终端 Chat 与 KV Cache 流式生成

## 适用场景

- 从零动手实现并理解大语言模型训练的每一段链路
- 在单机环境跑通小规模预训练与 SFT 实验
- 基于可检查、可复现的训练工程基线做研究扩展

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: **从 Tokenizer 到预训练评估，构建一套可读、可运行、可审计的小语言模型工程。**
> L35: TaiChu（太初）是一个面向研究、教学和工程验证的开源小语言模型项目。它关注的
> L7: 不封装现成大模型 API，而是把 Byte-level BPE、Decoder-only Transformer、统一数据、

## 星数曲线

```mermaid
xychart-beta
    title "Hsuant/TaiChu 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-15", "2026-12-27"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-28 17 → 2026-12-27 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `579500af5453` · [字段定义](../../DATASET.md)*
