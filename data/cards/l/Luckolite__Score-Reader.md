# Luckolite/Score-Reader

⭐ 20 · Java · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Luckolite/Score-Reader) · [官网](https://github.com/Luckolite/Sheet-Music-Recognition/blob/main/docs/README.md) · 个人维护

**面向乐谱使用者的离线光学乐谱识别工具，图片/PDF 转 MusicXML/MIDI**

提供 Python API、命令行工具（PyPI 包 score-reader）与 Java 解码器，将印刷乐谱图像和扫描 PDF 离线识别为 MusicXML、MIDI、JSON、MP3 及重排版 PDF。支持钢琴、小提琴与合奏谱的声部/小节解析，六弦与七弦吉他指弹谱（含装饰音、滑弦、推弦等技法），并遵循速度与踏板标记生成播放预览。附带可下载模型权重与基准测试数据。运行需 Python 3.10/3.11 与 Java 17+，识别可漏读音符或误读节奏，README 建议导出前核对。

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

- 离线识别印刷乐谱与扫描 PDF，导出 MusicXML/MIDI/JSON/MP3/重排版 PDF
- 支持 6/7 弦吉他指弹谱的技法识别（hammer-on、slide、bend 等）
- 附带 Apache-2.0 许可的模型权重与基准数据
- 自动处理倾斜、倒置页面与跨页扫描布局

## 适用场景

- 把扫描的钢琴谱或合奏谱转成可在记谱软件中编辑的 MusicXML
- 为乐谱扫描件生成 MIDI/MP3 跟奏音轨
- 将吉他指弹谱转为可播放的 MIDI 文件

## 场景标签

 · 领域:音乐/文档识别

## 证据(README 行号)

> L3: Convert sheet-music images and scanned PDFs to **MusicXML, MIDI, JSON, MP3 and engraved PDF**
> L4: with offline optical music recognition (OMR). Score Reader includes downloadable
> L64: python -m pip install "score-reader[pdf,audio]"

## 星数曲线

```mermaid
xychart-beta
    title "Luckolite/Score-Reader 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 14 --> 21
    line [15, 16, 17, 20, 20]
```

2026-12-14 15 → 2026-12-26 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1a2fe9017de0` · [字段定义](../../DATASET.md)*
