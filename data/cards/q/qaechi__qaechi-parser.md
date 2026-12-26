# qaechi/qaechi-parser

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/qaechi/qaechi-parser) · [官网](https://qaechi.github.io/qaechi-parser/) · 个人维护 · 中文 README

**给 RAG/业务系统的取证式文档抽取库：每个值带引文和页码**

qaechi 框架的抽取层：读取 PDF/PPTX/XLSX/CSV/DOCX/HWPX/HTML 等文档，按固定规则加载、分块、检索、抽取并评分，每个返回值都附 quote、page 与 chunkId 证据，并用逐字校验核对 LLM 引文是否存在于原文；第二轮 groundedness 评分输出 yes/no/unknown，模型不确定时返回 null 而非猜测。系统本身只提出建议值，接受与否由下游系统决定；无密钥时以 stub 模式运行返回 null。支持可选 LangGraph 运行、Tesseract OCR 及身份证号出模型前脱敏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个值附带 quote/page/chunkId 溯源，并对 LLM 引文做逐字源文校验
- groundedness 二次评分（yes/no/unknown），无密钥时为 unknown 而非乐观 yes
- 支持 PDF/PPTX/XLSX/CSV/DOCX/HWPX/HTML/图片等格式，表格不跨块拆分
- 可选 ID 号脱敏（QAECHI_MASK_FOR_MODEL）与针对注入指令的检测

## 适用场景

- 为 RAG 管道提供带出处的结构化抽取结果
- 将合同、账本等文档字段抽取接入 ERP 或人工复核队列
- 扫描件 PDF 通过 Tesseract OCR 读取并标注 ocr 溯源
- 向外部 LLM 发送文本前遮蔽身份证号等敏感号码

## 场景标签

`文档解析` `RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L22: qaechi-parser is the extraction layer of the **qaechi** framework. It reads a document and
> L39: - **Groundedness grade.** A second pass labels results `yes` / `no` / `unknown`. No key means `unknown`, never an o
> L41: - **LangGraph optional.** Same nodes and edges run on LangGraph or on a built-in sequential runner.

## 星数曲线

```mermaid
xychart-beta
    title "qaechi/qaechi-parser 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ccc48ce5676c` · [字段定义](../../DATASET.md)*
