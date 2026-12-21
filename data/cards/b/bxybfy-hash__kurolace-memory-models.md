# bxybfy-hash/kurolace-memory-models

⭐ 26 · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/bxybfy-hash/kurolace-memory-models) · [官网](https://huggingface.co/kurolace) · 个人维护 · 中文 README

**陪伴式 AI 记忆库用的中文端侧嵌入与重排模型系列**

一组面向手机 CPU 离线推理的中文 ONNX 模型：22.9 MB 两个小粗排（512d）、98 MB QAT-INT8 / 194.3 MB FP16 主力粗排（768d）与 23.2 MB 交叉编码器精排，基于 bge-zh-v1.5 底座经 Qwen3-Reranker-4B 与 bge-reranker-v2-m3 双教师蒸馏，并给出 3B-Sent 句级切分、SQ8 向量压缩与 Margin-Gated Skip 等配套工程方案。官方在 20,000+ 样本基准上与 Qwen3-Embedding-0.6B 等模型对比并公开完整跑分数据。运行仅需 onnxruntime 与 numpy，附 Android 端侧移植注意事项。语料为公开数据集，商业部署需自行核验上游许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 粗排+精排共 5 个 ONNX 模型，最小 22.9 MB，单句 CPU 推理毫秒级
- 纯 Python 分词器，运行仅依赖 onnxruntime 与 numpy，零 PyTorch
- 20,000+ 零泄露基准完整跑分表与原始 JSON 报告随仓库发布
- 3B-Sent 句级切分与 Margin-Gated Skip 免去 41–48% 精排计算

## 适用场景

- 给本地陪伴 AI / 聊天记忆库做离线语义检索与精排
- 在 Android 手机 CPU 上跑中文向量召回，不依赖云端向量库
- 对长段多事实记忆做句级切分召回与防串台过滤

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **彻底摆脱云端向量库依赖，直接转为手机 CPU 本地硬跑**——这是一套专为**陪伴式 AI 长期记忆与历史对话联想**微调的中文端侧轻量模型系列（`22.9 MB` 极速/强化双小粗排 + `98 MB` QAT-INT8 
> L135: 仓库内置了与 HuggingFace `BertTokenizer` 逐 token 100% 一致的纯 Python 分词器（examples/bert_tokenizer.py），只需 `onnxruntime` 和 `nu

## 星数曲线

```mermaid
xychart-beta
    title "bxybfy-hash/kurolace-memory-models 星数(近 12 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1 --> 28
    line [3, 6, 15, 18, 19, 20, 21, 22, 24, 25, 26, 26]
```

2026-12-07 3 → 2026-12-21 26（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f387950f0928` · [字段定义](../../DATASET.md)*
