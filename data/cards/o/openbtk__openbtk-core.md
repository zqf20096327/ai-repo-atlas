# openbtk/openbtk-core

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openbtk/openbtk-core) · [官网](http://www.openbtk.ai/openbtk-core/) · 组织维护

**给开发生物医学 AI 应用的人提供临床数据处理与 RAG 构建工具**

一个 Python 库，面向在临床/生物医学数据上构建 AI 应用的人员：提供 HIPAA Safe Harbor 类别的 PHI 去标识化（规则+可选 spaCy NER 集成）、FHIR R4/HL7 v2/OMOP CDM 数据读取、带 SourceRef 溯源的 RAG、医疗 LLM 护栏与术语服务，每次流水线运行自动生成 RunManifest 运行记录。采用流式执行（官方测量 10M 笔记 0.074 GB 峰值 RSS），核心仅六个运行时依赖；明确声明非医疗设备、不构成合规本身，i2b2/n2c2 基准未运行，数字来自合成语料。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PHI 去标识化：规则识别器+可选 NER，四种变换模式与日期偏移
- EHR 读取：FHIR R4、HL7 v2、OMOP CDM 统一为 PatientRecord 模式
- 每次流水线运行自动生成 RunManifest 溯源记录，无关闭开关
- 本地专用策略：各 provider 声明是否外发数据，可拒绝离站调用

## 适用场景

- 把 FHIR/OMOP 患者数据接入应用前先做去标识化
- 构建带来源引用和医疗护栏的临床 RAG 流水线
- 在防火墙内本地运行临床文本处理，不外发数据
- 为临床信息学研究生成可复现的运行记录

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L28: In short, `openbtk` is an open-source **Python library for biomedical AI and
> L93: - **A registry-driven component framework** — loaders, preprocessors,
> L141:  reranker, and a RAG pipeline whose answers carry `SourceRef` provenance

## 星数曲线

```mermaid
xychart-beta
    title "openbtk/openbtk-core 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-13 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `cc551259c929` · [字段定义](../../DATASET.md)*
