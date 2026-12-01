# Bodhi42/Occular-ocr

⭐ 69 · Python · Apache-2.0 · 推送 2026-11-05 · [GitHub](https://github.com/Bodhi42/Occular-ocr) · 个人维护

**俄语文档 OCR 库：识别表单、证件、账单等俄文文档文本**

面向俄语文档的 Python OCR 库，管线由 DBNet 文本检测器、SVTR 识别器与俄语 n-gram 语言模型引导的 beam-search 解码器组成，权重以 OpenRAIL-M 许可发布。支持图片与 PDF 输入、表格转 Markdown/单元格、阅读顺序、自动纠偏、0/90/180/270° 旋转矫正、多进程并行处理 PDF，默认支持俄英双语并可通过多语言模型扩展 12 种西里尔字母语言。全部模型为 ONNX，CPU 开箱即用，可选 GPU 加速；pip 安装无需编译工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DBNet 检测 + SVTR 识别 + 俄语语言模型 beam-search 解码
- 图片/PDF 输入，表格输出 Markdown 或单元格，CLI 批量转 txt
- 全部模型 ONNX，CPU 开箱即用，gpu=True 走 ONNX Runtime CUDA
- 多进程并行处理 PDF，每 worker 约 1.1 GB 内存

## 适用场景

- 批量把俄语扫描件和拍照件转成可检索文本
- 识别护照、账单、发票等俄文文档中的行级文字与坐标
- 大型扫描 PDF 用多 worker 并行加速出文本

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L15: Occular-OCR is a document OCR library purpose-built for **Russian**. It pairs a DBNet text detector with an
> L125: text = ocr("document.png")        # an image, or a "scan.pdf"

## 星数曲线

```mermaid
xychart-beta
    title "Bodhi42/Occular-ocr 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-28", "2026-12-01"]
    y-axis "stars" 64 --> 101
    line [97, 98, 96, 74, 75, 76, 70, 67, 68, 69, 69]
```

2026-10-29 97 → 2026-12-01 69（-28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0f27b20cfef6` · [字段定义](../../DATASET.md)*
