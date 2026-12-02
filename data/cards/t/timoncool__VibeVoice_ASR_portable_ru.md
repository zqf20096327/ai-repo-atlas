# timoncool/VibeVoice_ASR_portable_ru

⭐ 41 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/timoncool/VibeVoice_ASR_portable_ru) · [官网](https://github.com/timoncool/speech-studio) · 个人维护

**Windows 离线语音识别便携包：一键运行 VibeVoice ASR**

面向 Windows 用户的便携式语音识别（ASR）打包项目，基于 Microsoft VibeVoice ASR 模型，将音频转为带时间戳的文本并支持说话人分离；界面完整俄语本地化，含深色主题。提供一键安装脚本（自动下载便携版 Python 3.12.8、CUDA 版 PyTorch、FFmpeg、Flash Attention 2 等）与源码安装两种方式，通过浏览器界面（Gradio）加载模型并识别麦克风或文件音频。官方 README 声明项目已停止开发，功能迁移至 Speech Studio。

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

- 音频转文字，带逐段时间戳与说话人分离
- 100% 离线运行，全部文件集中于单文件夹
- 提供完整模型与 4-bit 量化模型两种选择
- 安装脚本自动配置 Python/PyTorch/FFmpeg/Flash Attention 2

## 适用场景

- 在 Windows 本地离线转录俄语音频与视频
- 区分多人对话中谁在说话并生成时间戳
- 低显存显卡上用 4-bit 模型运行语音识别

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L6: **Портативное распознавание речи для Windows — Microsoft VibeVoice, установка в один клик, 100% офлайн.**
> L15: VibeVoice ASR — современная модель распознавания речи от Microsoft, которая преобразует аудио в текст с высокой точ
> L2: > **Проект больше не развивается.** Распознавание речи с разделением по говорящим и субтитры теперь в **Speech Studi

## 星数曲线

```mermaid
xychart-beta
    title "timoncool/VibeVoice_ASR_portable_ru 星数(近 2 点)"
    x-axis ["2026-10-30", "2026-12-02"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-10-30 41 → 2026-12-02 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3bbf1599a8c6` · [字段定义](../../DATASET.md)*
