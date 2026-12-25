# KingsleyOWO/Semark

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/KingsleyOWO/Semark) · 个人维护 · 中文 README

**自托管文档服务：把 PDF/Office/图片转成可校验的 RAG Markdown**

以 Docker 部署的自托管文档处理服务：用 MinerU 与 Word 原生解析抽取文本、表格和图片，将表单、流程图、图表与截图交给用户选择的视觉模型（本地 Ollama 或 OpenAI 兼容 API）读成可检索文本；随后逐页对照原文核验，段落级检查源文本是否遗漏，图片文字由草稿模型、复核模型与 OCR 三方比对，未验证区域明确标注而不猜测。输出 main.md、分片文档、chunks.jsonl、来源映射与质量报告，可直接导入知识库。数据处理可在本机/局域网内完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐页验证机制：源文本覆盖检查与图片三方读图比对，未验证内容标注 not verified
- 表单/流程图/截图转为结构化可检索文本，含字段、分支条件与界面路径
- 输出 chunks.jsonl（含来源块 ID）与质量/覆盖报告
- 可全本地运行（Ollama），文档不离开本机或局域网

## 适用场景

- 把含大量截图的手册转成可被检索的知识库内容
- 为 RAG 流水线准备带溯源与验证标记的 Markdown 分片
- 在本地/内网处理含敏感信息的文档

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: Semark is a self-hosted document processing service. It extracts text, tables and pictures with MinerU and native Wo
> L63: - `documents/`: the package to import into RAG — `main.md` plus a document for each picture, table and form. Its te

## 星数曲线

```mermaid
xychart-beta
    title "KingsleyOWO/Semark 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-26 26 → 2026-12-25 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d1d8b8b005d5` · [字段定义](../../DATASET.md)*
