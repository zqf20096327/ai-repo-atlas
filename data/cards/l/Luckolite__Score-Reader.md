# Luckolite/Score-Reader

⭐ 21 · Java · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Luckolite/Score-Reader) · [官网](https://github.com/Luckolite/Sheet-Music-Recognition/blob/main/docs/README.md) · 个人维护

**将乐谱图像/PDF 离线识别为 MusicXML、MIDI、JSON、MP3 的 OMR 工具**

Score Reader 是一个离线光学乐谱识别工具：输入印刷乐谱图片或扫描 PDF，识别音符、和弦、休止、倚音、反复记号、力度与演奏技法等元素，导出 MusicXML、MIDI、JSON、MP3 与重新排版的 PDF。提供 Python API、命令行工具（PyPI 包 score-reader）与 Java 解码器，附可下载模型权重。支持钢琴/小提琴/合奏谱与 6/7 弦吉他 Tab。运行需 Python 3.10/3.11 与 Java 17+，识别在本地执行。基准报告指出识别可能漏音符或误读节奏。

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

- 离线识别印刷乐谱与扫描 PDF，输出 MusicXML/MIDI/JSON/MP3
- 支持钢琴大谱表、独奏声部、合奏谱及 6/7 弦吉他 Tab
- 识别演奏记号：连音线、力度、踏板、弯音、滑音等并用于合成回放
- 代码与模型权重均为 Apache-2.0，含商业闭源使用

## 适用场景

- 把手头的乐谱扫描件转成可编辑的 MusicXML
- 为练习生成跟弹/跟奏的 MIDI 或 MP3 音轨
- 批量离线处理乐谱图像，不联网上传
- 将吉他 Tab 转为 MIDI 或重新排版 PDF

## 场景标签

 · 领域:音乐信息处理/OCR

## 证据(README 行号)

> L3: Convert sheet-music images and scanned PDFs to **MusicXML, MIDI, JSON, MP3 and engraved PDF**
> L108: The Python reader runs bundled-model OCR automatically on images and scanned PDFs.

## 星数曲线

```mermaid
xychart-beta
    title "Luckolite/Score-Reader 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 22
    line [15, 16, 17, 20, 21, 21]
```

2026-12-14 15 → 2027-01-02 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b1257ecbad40` · [字段定义](../../DATASET.md)*
