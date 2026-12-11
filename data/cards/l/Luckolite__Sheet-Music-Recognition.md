# Luckolite/Sheet-Music-Recognition

⭐ 14 · Java · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Luckolite/Sheet-Music-Recognition) · [官网](https://github.com/Luckolite/Sheet-Music-Recognition/blob/main/docs/README.md) · 组织维护

**离线乐谱识别工具：将乐谱图像/PDF转为 MusicXML、MIDI 等格式**

光学音乐识别（OMR）工具，读取乐谱图像与扫描 PDF，输出 MusicXML、MIDI、JSON、MP3 与排版的 PDF。提供 Python API、命令行工具（PyPI 包 score-reader）与 Java 解码器，包含可下载的模型权重，识别在本地离线运行。支持钢琴、小提琴与合奏谱、六弦/七弦吉他六线谱，可解析音符、和弦、反复、调号变化等。运行需 Python 3.10/3.11 与 Java 17+；MP3 合成需 FFmpeg，排印 PDF 功能仅限源码构建并使用捆绑的 LilyPond。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像/扫描 PDF 转 MusicXML、MIDI、JSON、MP3 与排印 PDF
- 识别在本地离线运行，附带可下载模型权重（Apache-2.0）
- 支持六弦/七弦吉他六线谱及滑音、推弦等演奏技法
- 提供 Python API 与 Java API（Interpreter/SheetInterpreter.analyze）

## 适用场景

- 将扫描的乐谱 PDF 转为可编辑的 MusicXML
- 从乐谱图片生成试听播放音轨
- 识别吉他六线谱并导出节奏与效果标注

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: Convert sheet-music images and scanned PDFs to **MusicXML, MIDI, JSON, MP3 and engraved PDF**
> L5: model weights, a Java decoder and a Python API and command-line tool, available
> L98: The Python reader runs bundled-model OCR automatically on images and scanned PDFs.

## 星数曲线

```mermaid
xychart-beta
    title "Luckolite/Sheet-Music-Recognition 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 13, 14, 14]
```

2026-12-03 12 → 2026-12-11 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `76d8fd53b8a7` · [字段定义](../../DATASET.md)*
