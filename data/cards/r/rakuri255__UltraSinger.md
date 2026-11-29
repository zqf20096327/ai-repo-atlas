# rakuri255/UltraSinger

⭐ 566 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/rakuri255/UltraSinger) · 个人维护

**从音乐自动生成 UltraStar 歌词音高文件与 MIDI 的 AI 工具**

UltraSinger 是一个从音频/视频自动创建 UltraStar.txt、MIDI 和乐谱的工具：使用多个 AI 模型从人声中转录文本并检测音高，自动打节拍、加文本、生成卡拉OK文件，还支持对现有 UltraStar 文件重新定音并计算游戏内可能得分。输入支持本地文件、YouTube 链接与 UltraStar 文件；人声先经分离再送入模型，音高用 SwiftF0 模型检测（默认量化到歌曲调性）。转录用 Whisper（支持多语言，非默认语言可从 Hugging Face 拉取音素模型）；乐谱生成需系统安装 MuseScore。项目仍在开发中，建议仅用于 Creative Commons 许可歌曲。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 多 AI 模型组合：Whisper 转录 + SwiftF0 音高检测 + 人声分离
- 输入支持本地文件、YouTube 与已有 UltraStar 文件重定音
- 输出 UltraStar.txt、MIDI 与乐谱，支持多格式版本
- GPU（NVIDIA CUDA）加速可选，也可强制 CPU 运行

## 适用场景

- 从歌曲自动生成 UltraStar 卡拉OK文件
- 给现有 UltraStar 文件重新定音并计算游戏得分
- 从音乐生成 MIDI 与乐谱

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L18: UltraSinger is a tool to automatically create UltraStar.txt, midi and notes from music.
> L22: Multiple AI models are used to extract text from the voice and to determine the pitch.

## 星数曲线

```mermaid
xychart-beta
    title "rakuri255/UltraSinger 星数(近 11 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-19", "2026-11-29"]
    y-axis "stars" 547 --> 567
    line [548, 549, 550, 549, 551, 548, 559, 561, 563, 566, 566]
```

2026-10-26 548 → 2026-11-29 566（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `1d6f8ea74803` · [字段定义](../../DATASET.md)*
