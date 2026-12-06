# timoncool/VibeVoice_ASR_portable_ru

⭐ 41 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/timoncool/VibeVoice_ASR_portable_ru) · [官网](https://github.com/timoncool/speech-studio) · 个人维护

**Windows 便携版微软 VibeVoice 语音识别工具，全离线运行**

将 Microsoft VibeVoice ASR 模型打包为 Windows 便携应用：一键安装脚本自动配置便携 Python 3.12.8、CUDA 版 PyTorch、FFmpeg 与 Flash Attention 2，界面全俄语本地化。提供高精度语音转文本、说话人分离、逐段时间戳，支持通过 FFmpeg 读取多种音视频格式，可选 4-bit 量化模型以节省显存。应用完全隔离运行，文件不落在自身目录之外。README 声明项目已停止开发，功能迁移至 Speech Studio。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Microsoft VibeVoice ASR 的离线语音识别与说话人分离
- 一键安装：自动下载便携 Python、CUDA 版 PyTorch、FFmpeg
- 提供 4-bit 量化模型，显存占用约 4GB
- 支持 MP3/WAV/MP4/MKV 等音视频格式输入

## 适用场景

- 将录音或视频中的语音转为带时间戳的文本
- 区分多人对话中谁在说话
- 无网络环境下在 Windows 本地运行语音识别

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L6: **Портативное распознавание речи для Windows — Microsoft VibeVoice, установка в один клик, 100% офлайн.**
> L15: VibeVoice ASR — современная модель распознавания речи от Microsoft, которая преобразует аудио в текст с высокой точ
> L19: - Распознавание речи в текст с высокой точностью

## 星数曲线

```mermaid
xychart-beta
    title "timoncool/VibeVoice_ASR_portable_ru 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-06 41 → 2026-12-06 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8f4a7c7ca67c` · [字段定义](../../DATASET.md)*
