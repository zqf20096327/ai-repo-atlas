# maveryn/punctuation-restoration

⭐ 227 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/maveryn/punctuation-restoration) · 个人维护

**为英语与孟加拉语提供基于 Transformer 的标点恢复模型**

W-NUT 2020 (EMNLP workshop) 论文的官方实现：微调 BERT/RoBERTa/XLM-RoBERTa 等 Transformer 语言模型，后接双向 LSTM 与线性层，在各序列位置预测标点符号，用于为无标点文本恢复标点。提供英语与孟加拉语数据集、训练与测试脚本、数据增强选项（替换/删除）以及可下载的预训练模型和 inference 模块，可直接处理原始文本文件并输出带标点的文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 英语与孟加拉语（低资源语言）标点恢复任务实现
- 支持多种预训练模型（RoBERTa、XLM-R 等）及可选 CRF 层
- 数据增强机制（替换/删除，含 alpha 参数）
- 提供预训练权重与 inference 脚本直接生成带标点文本

## 适用场景

- 为语音识别输出的英文文本补全标点
- 为孟加拉语等低资源语言的文本恢复标点符号
- 复现论文实验或在自定义数据上训练标点恢复模型

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L14: We fine-tune a Transformer architecture based language model (e.g., BERT) for the punctuation restoration task.
> L62: You can run inference on unprocessed text file to produce punctuated text using `inference` module. Note that if th

## 星数曲线

```mermaid
xychart-beta
    title "maveryn/punctuation-restoration 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 226 --> 228
    line [227, 227]
```

2026-12-21 227 → 2026-12-22 227（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b9b4a82bd089` · [字段定义](../../DATASET.md)*
