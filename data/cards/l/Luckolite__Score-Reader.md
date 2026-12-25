# Luckolite/Score-Reader

⭐ 20 · Java · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Luckolite/Score-Reader) · [官网](https://github.com/Luckolite/Sheet-Music-Recognition/blob/main/docs/README.md) · 个人维护

**将乐谱图片/PDF 离线转成 MusicXML、MIDI、MP3 的 OMR 工具**

Score Reader 提供离线光学乐谱识别：输入乐谱图片与扫描 PDF，输出 MusicXML、MIDI、JSON、MP3 与雕版 PDF。提供 PyPI 包、命令行工具、Python API 与 Java 解码器，并附可下载模型权重。支持钢琴、小提琴、合奏印刷谱与六/七弦吉他谱（含节奏估计与演奏技法符号）。捆绑 v4 模型来自自研合成训练谱系；要求 Python 3.10/3.11 与 Java 17+，另有基准数据与 Android 演示应用。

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

- 离线本地处理，支持图片与扫描 PDF 输入
- 导出 MusicXML、MIDI、JSON、MP3 与 LilyPond 雕版 PDF
- 支持六/七弦吉他谱及滑音、击勾弦、揉弦等技法，节奏缺失时自动估计
- 提供 Python/Java API、独立 JAR 与可选 ONNX 管线

## 适用场景

- 把扫描乐谱转成可编辑的 MusicXML
- 为乐谱生成可播放的 MIDI/MP3 预览
- 识别吉他谱并自动补全节奏

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: Convert sheet-music images and scanned PDFs to **MusicXML, MIDI, JSON, MP3 and engraved PDF**
> L31: Requires **Python 3.10 or 3.11** and **Java 17+** on your PATH (or via `JAVA_HOME`).
> L89: The Python reader runs bundled-model OCR automatically on images and scanned PDFs.

## 星数曲线

```mermaid
xychart-beta
    title "Luckolite/Score-Reader 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 21
    line [15, 16, 17, 20, 20]
```

2026-12-14 15 → 2026-12-25 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `59b3ab8e6b4e` · [字段定义](../../DATASET.md)*
