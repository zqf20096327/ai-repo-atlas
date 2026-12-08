# tesseract-ocr/tesseract

⭐ 77,826 · C++ · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/tesseract-ocr/tesseract) · [官网](https://tesseract-ocr.github.io/) · 组织维护

**OCR 引擎：识别 100+ 种语言的图片文字**

开源 OCR 引擎，包含 C/C++ 库 libtesseract 和命令行程序 tesseract。第 4 版起提供基于 LSTM 神经网络的行识别引擎，同时通过 --oem 0 保留第 3 版字符模式识别的旧引擎。支持 Unicode/UTF-8，开箱支持 100 多种语言；输入支持 PNG、JPEG、TIFF 等图像格式；输出支持纯文本、hOCR、PDF、TSV、ALTO、PAGE 等格式；可通过训练识别其他语言。不含 GUI 应用，运行依赖 Leptonica 图像库和 traineddata 语言数据文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 8.1 天,年发版 2,205 位贡献者
- 涨星:近 1 天 **+18**(自 20261016 起算)
- 平台:WINDOWS · 协议:—

## 能力要点

- LSTM 神经网络 OCR 引擎与旧版字符模式引擎（--oem 0）双模式
- 开箱识别 100 多种语言，可自行训练新语言
- 输出格式覆盖纯文本/hOCR/PDF/TSV/ALTO/PAGE
- 提供 C/C++ API 及多语言 wrapper

## 适用场景

- 从扫描件或图片中提取文字到文本或 PDF
- 为自己的应用集成文字识别能力（C/C++ API 或语言绑定）
- 训练模型识别新的语言或字符集

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L14: This package contains an **OCR engine** - `libtesseract` and a **command line program** - `tesseract`.
> L16: Tesseract 4 adds a new neural net (LSTM) based OCR engine which is focused on line recognition, but also still supp

## 星数曲线

```mermaid
xychart-beta
    title "tesseract-ocr/tesseract 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 77373 --> 77846
    line [77412, 77449, 77465, 77486, 77499, 77512, 77525, 77547, 77564, 77582, 77590, 77603, 77613, 77621, 77631, 77659, 77672, 77695, 77706, 77713, 77730, 77751, 77771, 77784, 77796, 77807, 77807]
```

2026-11-08 77,412 → 2026-12-08 77,807（+395）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `83ae30998f08` · [字段定义](../../DATASET.md)*
