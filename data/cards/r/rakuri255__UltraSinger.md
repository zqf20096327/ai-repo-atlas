# rakuri255/UltraSinger

⭐ 576 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/rakuri255/UltraSinger) · 个人维护

**从音乐自动生成 UltraStar 歌词音符与 MIDI 的卡拉OK制作工具**

UltraSinger 是命令行工具，从本地音频/视频文件或 YouTube 链接自动生成 UltraStar.txt、MIDI 与乐谱：先用人声分离提取 vocals，再用 Whisper 转写歌词（支持多语言、可接 Hugging Face 上的音素 ASR 模型），用 SwiftF0 模型检测音高，并自动打拍、连字、按调性量化音符。还可对现有 UltraStar 文件重新定音并计算游戏内可能得分。生成乐谱需系统安装 MuseScore；GPU 加速需 NVIDIA CUDA。项目声明仍在开发中，部分选项尚不可用。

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

- Whisper 转写歌词 + SwiftF0 音高检测的多模型流水线
- 输入支持本地文件（读取 ID3 标签并查 MusicBrainz）与 YouTube 链接
- 自动人声分离、打拍、连字与调性量化
- 支持重新定音现有 UltraStar 文件并计算游戏得分

## 适用场景

- 把自己喜欢的歌曲自动做成 UltraStar 卡拉OK文件
- 为现有 UltraStar 文件重新检测音高并生成 MIDI 和乐谱
- 通过 yt-dlp 处理 YouTube 音源并生成歌词音符

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L18: UltraSinger is a tool to automatically create UltraStar.txt, midi and notes from music.
> L22: Multiple AI models are used to extract text from the voice and to determine the pitch.

## 星数曲线

```mermaid
xychart-beta
    title "rakuri255/UltraSinger 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 562 --> 577
    line [563, 566, 568, 570, 571, 572, 573, 574, 575, 576, 576]
```

2026-11-17 563 → 2026-12-17 576（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c32158fd4516` · [字段定义](../../DATASET.md)*
