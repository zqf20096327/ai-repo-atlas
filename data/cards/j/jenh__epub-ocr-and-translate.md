# jenh/epub-ocr-and-translate

⭐ 45 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/jenh/epub-ocr-and-translate) · [官网](https://sevenminuteserver.com/post/2019-10-17-machine-translation-on-a-budget-google-colab-and-aws-spot-instances-with-opennmt-py/) · 个人维护

**本地优先的 PDF/EPUB OCR、翻译与双语电子书构建工具包**

面向扫描版或数字版 PDF/EPUB 的摄取-翻译-出版流水线：PyMuPDF 提取文本层并检测乱码历史 OCR 层，扫描件走 Tesseract 或 Vision LLM OCR（分页断点续传）；翻译后端支持本地 llama-server/Ollama、离线 NMT（ctranslate2）、OpenRouter 与 Gemini，带 --max-cost 花费熔断与 --dry-run 成本预估；输出 EPUB3、Typst 编译的 6×9" PDF（含双语对照版）及 JSONL/XML/TMX 对齐语料导出。要求 Python 3.11+，OCR 需 Tesseract。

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

- 本地 $0 运行路径：llama-server/Ollama 自动发现模型，针对 8 GB RAM 主机调优
- --max-cost 花费熔断与 --dry-run 各阶段 token/成本预估
- VLM OCR 分页 checkpoint，Ctrl+C 或费用中断后可续跑
- A/B 模型对比（--run）与 golden-jsonl/chat-jsonl/tmx 等语料导出

## 适用场景

- 把扫描版旧书 OCR 后翻译成双语对照电子书
- 完全离线、零 API 花费地翻译个人藏书
- 导出对齐语料用于评测、基准或微调数据集
- 对比多个模型在同一本书上的翻译效果

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **Local-first, zero-cost-friendly toolkit to ingest scanned or digital PDFs/EPUBs, translate them with local LLMs (`
> L66: - **OpenRouter (Fastest, Pennies per Book):** Calling hosted models via `OPENROUTER_API_KEY` is usually **much fast
> L69: ## Quickstart 1: Zero-Cost Local (`llama-server` + Typst + EPUB)

## 星数曲线

```mermaid
xychart-beta
    title "jenh/epub-ocr-and-translate 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-12-05 45 → 2026-12-07 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b9767147006b` · [字段定义](../../DATASET.md)*
