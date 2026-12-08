# PaddlePaddle/PaddleOCR

⭐ 93,966 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/PaddlePaddle/PaddleOCR) · [官网](https://www.paddleocr.com) · 组织维护 · 中文 README

**将 PDF/图片文档转为结构化数据的多语言 OCR 工具库**

PaddleOCR 提供 OCR 与文档解析能力：通过 PaddleOCR-VL 系列（0.9B VLM）和 PP-StructureV3 将 PDF 与图像转换为 Markdown/JSON，含布局分析、表格/公式/印章识别；PP-OCRv5/v6 提供场景文字检测识别，单模型支持 50 语言、共覆盖 109-111 种语言。支持 NVIDIA GPU、Intel CPU、昆仑芯 XPU 等硬件后端，可经 Paddle/Transformers/ONNX Runtime 推理，提供浏览器 SDK PaddleOCR.js、C++ 本地部署与服务化部署方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 32.2 天,年发版 8,283 位贡献者
- 涨星:近 1 天 **+65**(自 20261016 起算)
- 平台:LINUX · 协议:OPENAI-API

## 能力要点

- 文档解析：PaddleOCR-VL/PP-StructureV3 输出 Markdown/JSON，支持表格、公式、图表、印章识别
- 场景 OCR：PP-OCRv6 单模型覆盖 50 语言，全库支持 100+ 语言
- 多后端推理：Paddle 静态/动态图、Transformers、ONNX Runtime，支持 GPU/CPU/XPU
- PaddleOCR.js 浏览器推理 SDK 与 C++ 本地部署（Linux/Windows）

## 适用场景

- 把 PDF 论文/报告解析成 Markdown 供 RAG 使用
- 识别身份证、街景、书籍等图片中的文字
- 批量处理多语言文档的版面分析与内容提取
- 微调 LLM 前构建高质量文档数据集

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L24: * **Document VLM**: **PaddleOCR-VL-1.8 (0.9B)** combines PP-DocLayoutV4 layout analysis with region-level recogniti
> L31: * **100+ Languages Supported**: Native recognition for a vast global library. **PP-OCRv6** supports 50 languages wi

## 星数曲线

```mermaid
xychart-beta
    title "PaddlePaddle/PaddleOCR 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 92291 --> 94019
    line [92435, 92534, 92585, 92640, 92677, 92702, 92718, 92775, 92818, 92868, 92911, 92952, 92983, 93009, 93087, 93212, 93317, 93395, 93421, 93464, 93522, 93615, 93706, 93791, 93843, 93875, 93875]
```

2026-11-08 92,435 → 2026-12-08 93,875（+1,440）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `78ab57eedeb9` · [字段定义](../../DATASET.md)*
