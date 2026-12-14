# bhimrazy/receipt-ocr

⭐ 772 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/bhimrazy/receipt-ocr) · [官网](https://receipt-ocr.bhimraj.com.np/?utm_source=github&utm_medium=referral&utm_campaign=receipt-ocr-oss) · 个人维护

**开发者用视觉 LLM 将收据照片转结构化 JSON 的库/CLI/API**

以 Python 库、CLI 和 FastAPI 服务三种形态提供：读取收据照片，将图片（最长边缩至 1080px）连同基于 JSON schema 生成的提示词发送给支持图像输入的 OpenAI 兼容模型，解析回复为含商户、地址、日期、总额与明细行的结构化 JSON。默认使用 OpenAI，可经 OPENAI_BASE_URL 切换 Gemini、Groq 等；支持自定义 schema、temperature 与三种 response_format（json_object/json_schema/text）。另有独立 Tesseract 模块（OpenCV 边缘检测裁剪后 OCR）输出纯文本，需单独安装 Tesseract。需 Python 3.11+ 与自备 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、Python 库、FastAPI 服务三种形态，MIT 许可
- 支持任意 OpenAI 兼容端点（OpenAI/Gemini/Groq 等），可配自定义 JSON schema
- 独立 Tesseract 模块：OpenCV 轮检测裁剪后输出原始文本，无需 LLM
- 图片自动缩放至最长边 1080px，支持 json_object/json_schema/text 三种响应格式

## 适用场景

- 把收据/发票照片批量转成可入库的结构化 JSON
- 通过 REST API 将收据识别集成到记账或报销流程
- 无 LLM 依赖场景下用 Tesseract 模块提取收据原始文本

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L19: Receipt OCR is a Python library and CLI that turns a photo of a receipt into structured JSON: merchant, address, da
> L38: - OpenAI-compatible providers: OpenAI, Gemini, Groq, or another endpoint set with `OPENAI_BASE_URL`
> L154: The `receipt_ocr` package (`src/receipt_ocr/`) resizes the image to at most 1080 px on its longest side, sends it 

## 星数曲线

```mermaid
xychart-beta
    title "bhimrazy/receipt-ocr 星数(近 16 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 755 --> 773
    line [756, 757, 756, 758, 760, 759, 761, 763, 764, 766, 767, 768, 769, 771, 772, 772]
```

2026-11-15 756 → 2026-12-14 772（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `15642242573c` · [字段定义](../../DATASET.md)*
