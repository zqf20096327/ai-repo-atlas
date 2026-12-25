# jenh/epub-ocr-and-translate

⭐ 45 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jenh/epub-ocr-and-translate) · [官网](https://sevenminuteserver.com/post/2019-10-17-machine-translation-on-a-budget-google-colab-and-aws-spot-instances-with-opennmt-py/) · 个人维护

**本地优先的 PDF/EPUB OCR 翻译与双语书制作工具包**

eoat 是一个 Python CLI 工具链：读取扫描版或数字版 PDF/EPUB，用 Tesseract 或视觉 LLM 做 OCR，通过本地 llama-server/Ollama、OpenRouter、任意 OpenAI 兼容网关、离线 ctranslate2 或 Gemini 翻译，生成 EPUB3、Typst PDF（含双语版）并导出 JSONL/XML/TMX/CSV 数据集。支持 --max-cost 花费上限、--dry-run 预检、逐页断点续跑，以及 --run 多模型 A/B 对比。需要 Python 3.11+，OCR 场景另需 Tesseract；Windows 需 WSL2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持本地 LLM（llama-server/Ollama）、OpenRouter、OpenAI 兼容网关、ctranslate2、Gemini 多后端翻译
- --max-cost 花费上限与 --dry-run 预检，VLM OCR 逐页 checkpoint 断点续跑
- 输出双语 EPUB/PDF，并可导出 golden-jsonl/chat-jsonl/tmx/xml/csv 数据集
- 内置 eoat-book-workflow 技能供 Claude Code 等编码 Agent 驱动流程

## 适用场景

- 把扫描版书籍 OCR 后翻译成另一种语言并生成双语 EPUB
- 在无 API 支出的本地环境下离线翻译图书
- 为评测/微调导出对齐的源文-译文 JSONL 数据集
- 用同一本书对比多个翻译模型的效果与成本

## 场景标签

`OCR` `模型评测` `AI 写作` · 领域:评测与运维

## 证据(README 行号)

> L5: **Local-first, zero-cost-friendly toolkit to ingest scanned or digital PDFs/EPUBs, translate them with local LLMs (`
> L63: 3. **Ask naturally for the book, scope, and outputs you want** (chapters vs. full book, source/target/bilingual EPU

## 星数曲线

```mermaid
xychart-beta
    title "jenh/epub-ocr-and-translate 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-25"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-12-05 45 → 2026-12-25 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `fae2a7837e50` · [字段定义](../../DATASET.md)*
