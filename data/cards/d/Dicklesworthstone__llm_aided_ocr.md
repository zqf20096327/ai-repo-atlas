# Dicklesworthstone/llm_aided_ocr

⭐ 3,013 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Dicklesworthstone/llm_aided_ocr) · 个人维护

**用本地或 API 大模型修正 Tesseract OCR 输出的 PDF 转 Markdown 工具**

针对扫描版 PDF 的多步处理管线：先经 pdf2image 转图像并做去斜、CLAHE、去噪、二值化等预处理，再用 Tesseract 提取文本；随后按句子边界与重叠切分块，通过两轮 LLM 调用（本地 GGUF 模型或 OpenAI/Anthropic API）修正 OCR 错误并可选格式化为 Markdown，再经确定性接缝拼接与内容守恒校验（数字召回、词数守恒、词汇/嵌入相似度）输出质量评估。依赖 Python 3.12+ 与 Tesseract 引擎，通过 .env 配置模型与 token 预算；文档说明处理大文档耗时且依赖所用 LLM 质量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF→图像→Tesseract OCR→LLM 纠错→Markdown 的完整管线
- 支持本地 GGUF 模型（llama-cpp-python）与 OpenAI/Anthropic API 双路径
- 确定性内容守恒校验：数字/脚注保留、词数守恒、词汇与嵌入相似度
- 异步并发处理、指数退避重试与动态 token 调整

## 适用场景

- 把扫描版 PDF 批量转成可读的 Markdown 文档
- 修正历史文献或信件扫描件中的 OCR 错字
- 在离线环境用本地 GGUF 模型完成 OCR 后处理

## 场景标签

`OCR` `文档解析` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5: The LLM-Aided OCR Project is an advanced system designed to significantly enhance the quality of Optical Character R
> L19: - Advanced error correction using LLMs (local or API-based)
> L205: 1. **PDF Conversion**: Converts input PDF into images at configurable DPI (`PDF_DPI=300` by default) using `pdf2im

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/llm_aided_ocr 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-26"]
    y-axis "stars" 3011 --> 3016
    line [3013, 3012, 3015, 3014, 3013, 3014, 3013, 3013]
```

2026-11-27 3,013 → 2026-12-26 3,013（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `840a3c67e491` · [字段定义](../../DATASET.md)*
