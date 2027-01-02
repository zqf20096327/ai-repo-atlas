# rakuri255/UltraSinger

⭐ 585 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/rakuri255/UltraSinger) · 个人维护

**从音乐自动生成 UltraStar 歌词、音高与 MIDI 的卡拉OK工具**

命令行工具，输入本地音视频文件、YouTube 链接或已有 UltraStar.txt，自动分离人声、用 Whisper 转录歌词、用 SwiftF0 模型检测音高，生成 UltraStar.txt、MIDI、乐谱与卡拉OK文件，并可对现有 UltraStar 文件重新定音与计算游戏得分。安装需 Python 3.12 与 ffmpeg，提供各 OS 安装脚本，可选 NVIDIA CUDA GPU 加速；large 模型需 8GB 以上显存。项目自述仍在开发中，部分选项尚未完成。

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

- Whisper 转录歌词并支持多语言对齐模型，可从 Hugging Face 自动下载
- SwiftF0 模型检测音高并按歌曲调性量化
- 从 ID3 标签或文件名检索 MusicBrainz 元数据
- 支持 Docker/Podman 容器化运行

## 适用场景

- 把自己喜欢的歌曲自动做成 UltraStar 卡拉OK文件
- 为现有 UltraStar 文件重新标注音高并计算得分
- 从 YouTube 视频生成带歌词与音符的 MIDI/乐谱

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L18: UltraSinger is a tool to automatically create UltraStar.txt, midi and notes from music.
> L22: Multiple AI models are used to extract text from the voice and to determine the pitch.

## 星数曲线

```mermaid
xychart-beta
    title "rakuri255/UltraSinger 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 567 --> 585
    line [568, 570, 571, 572, 573, 574, 575, 576, 577, 578, 579, 580, 581, 582, 583, 584, 584]
```

2026-12-04 568 → 2027-01-02 584（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `20647775f314` · [字段定义](../../DATASET.md)*
