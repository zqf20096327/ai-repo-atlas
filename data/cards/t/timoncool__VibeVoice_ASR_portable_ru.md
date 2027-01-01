# timoncool/VibeVoice_ASR_portable_ru

⭐ 41 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/timoncool/VibeVoice_ASR_portable_ru) · [官网](https://github.com/timoncool/speech-studio) · 个人维护

**Windows 离线语音识别便携包：一键运行 Microsoft VibeVoice ASR**

将 Microsoft VibeVoice ASR 模型打包为 Windows 便携版应用：提供一键安装脚本（自动配置便携 Python 3.12.8、CUDA 版 PyTorch、FFmpeg、Flash Attention 2），通过浏览器界面（Gradio）上传音频或录音并生成带说话人分离与时间戳的转写文本，100% 离线运行，界面全俄语。提供完整版（约 8GB 显存）与 4-bit 量化版（约 4GB 显存）两种模型。README 顶部声明项目已停止维护，功能迁移至 Speech Studio。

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

- 一键安装：自动下载便携 Python、CUDA 版 PyTorch、FFmpeg 等依赖
- 语音转文字并输出说话人分离与逐段时间戳
- 100% 离线运行，支持 4-bit 量化模型节省显存
- 通过 FFmpeg 支持 MP3/WAV/MP4/MKV 等多种音视频格式

## 适用场景

- 在无网络环境下把录音转写为文字
- 处理多人对话音频并区分说话人
- 从视频文件中提取音轨并生成字幕用文本

## 场景标签

`语音识别` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L6: **Портативное распознавание речи для Windows — Microsoft VibeVoice, установка в один клик, 100% офлайн.**
> L15: VibeVoice ASR — современная модель распознавания речи от Microsoft, которая преобразует аудио в текст с высокой точ
> L19: - Распознавание речи в текст с высокой точностью

## 星数曲线

```mermaid
xychart-beta
    title "timoncool/VibeVoice_ASR_portable_ru 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 39 --> 42
    line [41, 40, 41, 41]
```

2026-12-03 41 → 2027-01-01 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `961722f6728a` · [字段定义](../../DATASET.md)*
