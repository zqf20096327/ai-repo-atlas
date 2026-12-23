# bxybfy-hash/kurolace-memory-models

⭐ 29 · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/bxybfy-hash/kurolace-memory-models) · [官网](https://huggingface.co/kurolace) · 个人维护 · 中文 README

**为陪伴式 AI 长期记忆微调的中文端侧离线 embedding 与重排模型集**

提供一组 ONNX 格式中文模型：22.9 MB 双小型粗排（v1/v1.1）、98–194 MB 主力粗排（v1 与 V1.5 陪伴增强版）与 23.2 MB 交叉编码器迷你精排，面向手机 CPU 离线运行，配套 3B-Sent 句级切分、SQ8 向量压缩与 Margin-Gated Skip 等工程方案。README 附 20,000+ 样本评测数据与 JSON 原始报告，提供 GitHub Releases、魔搭与 HuggingFace 下载。运行仅依赖 onnxruntime 与 numpy，无需 PyTorch。V1.5 起改为个人非商用许可并含排除条款。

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

- 粗排（Bi-Encoder）+ 精排（Cross-Encoder）两阶段记忆检索模型组合，全 ONNX INT8/FP16 格式
- 模型体积 22.9–194.3 MB，README 称 4 线程 CPU 单句延迟 1.85–31.93 ms
- 配套工程方案：3B-Sent 句级切分、SQ8 向量压缩（4 倍省内存）、Margin-Gated Skip 跳过精排
- 内置与 HuggingFace BertTokenizer 逐 token 一致的纯 Python 分词器，零 PyTorch 依赖

## 适用场景

- 给本地/端侧陪伴 AI 搭建离线的长期记忆检索库
- 在手机 CPU 上做多轮对话历史召回与上下文追问
- 对旧聊天记录做语义检索并拦截无关记忆串台

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **彻底摆脱云端向量库依赖，直接转为手机 CPU 本地硬跑**——这是一套专为**陪伴式 AI 长期记忆与历史对话联想**微调的中文端侧轻量模型系列（`22.9 MB` 极速/强化双小粗排 + `98–111.5 MB` INT
> L7: *English TL;DR: Offline Chinese Bi-Encoder (`22.9 MB` small-v1/v1.1 · `98–111.5 MB` INT8 / `194.3 MB` FP16 base `v1`
> L87: - **精排模型（交叉编码器：`reranker-tiny`）=「火眼金睛终审官」**

## 星数曲线

```mermaid
xychart-beta
    title "bxybfy-hash/kurolace-memory-models 星数(近 13 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1 --> 31
    line [3, 6, 15, 18, 19, 20, 21, 22, 24, 25, 26, 28, 29]
```

2026-12-07 3 → 2026-12-23 29（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `032a259d2630` · [字段定义](../../DATASET.md)*
