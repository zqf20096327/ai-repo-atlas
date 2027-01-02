# SAPTARSHI-coder/lasa-drug-error-detection

⭐ 10 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/SAPTARSHI-coder/lasa-drug-error-detection) · [官网](https://ai-based-detection-of-confusable-drug.onrender.com/) · 个人维护

**面向临床场景检测易混淆药名（LASA）的决策支持系统**

基于字符串相似度与集成机器学习的 LASA 药名混淆检测系统：通过 pdfplumber 解析 ISMP 警示 PDF 构建训练数据，计算 9 维相似度特征，训练 Random Forest 与 Gradient Boosting 并自动选优序列化；推理时用正则+词典 NER 从临床文本提取药名/剂量/给药途径，聚合 ML 分数、ISMP 已知对加成、诊断上下文不匹配惩罚与语音转写置信度，输出分层风险级别与结构化 reasons 数组。提供 FastAPI 三端点与网页/语音输入界面；声明的自测指标为 AUC-ROC 约 0.97。需先运行训练管道生成模型文件，否则部分端点返回 RuntimeError。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 维相似度特征（Levenshtein、Soundex、Metaphone 等）+ 双模型集成自动选优
- 从临床文本提取药名/剂量/途径，并结合患者诊断做上下文校验
- 四信号聚合决策引擎，输出分层风险与结构化 reasons
- OpenAI Whisper 语音转写输入，未安装时降级为 mock 回退

## 适用场景

- 处方/转抄环节对易混淆药名做实时风险提示
- 结合患者诊断校验药物类别是否匹配
- 通过语音或 REST API 提交临床文本获取 LASA 风险分析
- 复现 LASA 检测模型的训练与评估流程

## 场景标签

 · 领域:医疗健康/NLP

## 证据(README 行号)

> L23: This project demonstrates that a lightweight, interpretable machine learning system built on established string-sim
> L56: |**PDF-Based Dataset Construction**|Parses ISMP drug confusion alert PDFs via `pdfplumber` to extract labeled posit
> L62: |**Multi-Signal Decision Engine**|Aggregates base ML score, ISMP-known-pair boost, context mismatch penalty, and ST

## 星数曲线

```mermaid
xychart-beta
    title "SAPTARSHI-coder/lasa-drug-error-detection 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `1d5220a09dc4` · [字段定义](../../DATASET.md)*
