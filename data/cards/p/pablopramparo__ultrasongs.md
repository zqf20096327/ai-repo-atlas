# pablopramparo/ultrasongs

⭐ 11 · TypeScript · GPL-3.0 · 推送 2026-10-18 · [GitHub](https://github.com/pablopramparo/ultrasongs) · [官网](https://pablopramparo.github.io/ultrasongs/en/) · 个人维护

**本地从音频+歌词生成 Ultrastar Deluxe 歌曲文件的卡拉OK工具**

完全本地运行的流水线工具：Demucs 人声分离 → torchcrepe 逐字音高检测 → faster-whisper/WhisperX 转录与强制对齐 → 模糊歌词对齐与 BPM 节拍映射，最终生成 Ultrastar `.txt` 文件，附带 piano roll 可视化时间轴编辑器逐音符修正。支持上传多种音视频格式或粘贴 YouTube 链接（构建时可禁用），可导入并写入 Ultrastar Songs 文件夹。提供 Windows 安装包（Tauri + NSIS）与源码运行两种方式，界面含英/西双语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Demucs 人声分离 + torchcrepe 神经网络逐字音高检测
- faster-whisper 转录可用歌词偏置，WhisperX 强制对齐收紧字词时间
- piano roll 时间轴编辑器：逐音符编辑与实时麦克风音高跟踪
- 自动保存草稿，成品直接写入 Ultrastar Songs 文件夹

## 适用场景

- 把自己喜欢的音视频配上歌词做成 Ultrastar 卡拉OK歌曲
- 修正自动生成的音符时间轴并导出 .txt 文件
- 管理并导入已有的 Ultrastar 歌曲库

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Generate Ultrastar Deluxe song files from an audio or video file and its lyrics.
> L12: **Pipeline:** Demucs vocal separation → torchcrepe pitch detection → Whisper/WhisperX transcription → fuzzy lyric a

## 星数曲线

```mermaid
xychart-beta
    title "pablopramparo/ultrasongs 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-18 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `efab113384d5` · [字段定义](../../DATASET.md)*
