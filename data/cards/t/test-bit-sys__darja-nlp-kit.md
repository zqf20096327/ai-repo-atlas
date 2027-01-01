# test-bit-sys/darja-nlp-kit

⭐ 24 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/test-bit-sys/darja-nlp-kit) · [官网](https://test-bit-sys.github.io/darja-nlp-kit/) · 个人维护

**面向阿尔及利亚开发者的确定性达里贾语 NLP 引擎与知识库工具包**

零依赖的双语言（Python/TypeScript）阿尔及利亚达里贾语 NLP 工具包，定位为 LLM 前置的确定性预处理层：提供 COD 订单抽取、10 类 NER 与 PII 本地脱敏、10 类情感分类、讽刺检测、货币精确计算、CCP/RIP Modulo-97 校验、69 省与 1,541 市镇数据、CCP 运单 JSON 生成等 27 个 MCP 工具，并内置 SQLite FTS5+BM25+RRF 检索的 34.6 万条知识库与 367 万行去污染训练语料构建管线。通过 MCP 可接入 LLM，也可完全离线在 CPU 上独立运行。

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

- 27 个 MCP 工具，Python 与 TypeScript 100% 功能对齐，零第三方依赖
- SQLite FTS5 BM25 + DarjaPhonex 音素键 + RRF 融合检索 346,062 条知识记录
- PII 本地脱敏（Law 18-07）与 CCP/RIP Modulo-97 精确校验
- 367 万行去污染 Parquet 训练语料与 DzQwen-7B QLoRA/DPO 训练套件

## 适用场景

- 把 WhatsApp/Instagram 达里贾语订单消息转为可直接对接 Yalidine/ZR 等承运商的 JSON
- 云 LLM 调用前本地脱敏 PII 以满足阿尔及利亚 Law 18-07 合规
- 离线环境下做达里贾语分词、NER、情感与讽刺检测
- 构建阿尔及利亚主权 LLM 时生成去污染训练语料并跑评测基线

## 场景标签

`RAG` `微调` · 领域:知识与检索

## 证据(README 行号)

> L18: Zero-dependency, dual-language (**Python & TypeScript**) **Deterministic Algerian NLP Engine, Sovereign Knowledge L
> L53: - **Structured 10-Class Algerian NER & PII Redaction (`extract_ner` / `extractNer`, `redact_pii` / `redactPii`)** —
> L54: - **10-Class Algerian Emotion Classifier (`analyze_emotion` / `analyzeEmotion`)** — Zero-dependency TF-IDF logistic

## 星数曲线

```mermaid
xychart-beta
    title "test-bit-sys/darja-nlp-kit 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 25
    line [5, 6, 7, 12, 19, 23, 24, 24]
```

2026-12-18 5 → 2027-01-01 24（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `72dec98bed4d` · [字段定义](../../DATASET.md)*
