# xkeyC/rs_caption

⭐ 100 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/xkeyC/rs_caption) · 个人维护 · 中文 README

**离线实时字幕与翻译工具，识别系统声音并显示双语字幕**

用 Rust 编写的桌面应用，识别系统声音或麦克风输入，实时显示字幕与译文，也可为音视频文件生成 SRT/VTT/LRC/TXT 字幕。语音识别与翻译均在本机完成（基于 ONNX Runtime 运行 SenseVoice、Fun-ASR 等模型），翻译也可改用 OpenAI 兼容接口。带悬浮字幕条、术语表与热词纠错，并配 Android App 由电脑完成识别与翻译。需从 Releases 下载主程序与 CUDA 运行库，无 NVIDIA GPU 时可用 CPU 识别但翻译需在线接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时字幕与翻译，支持原文、译文和双语显示及悬浮置顶字幕条
- 为音视频文件生成 SRT、VTT、LRC、TXT 字幕
- 可选 SenseVoice/Fun-ASR 识别模型与 Hy-MT2/Qwen3 翻译模型，本机运行
- Android App 与电脑同一局域网配对，由电脑完成识别与翻译

## 适用场景

- 看外语视频或开会时实时显示双语字幕
- 为音视频文件批量生成字幕文件
- 用手机录制声音并在电脑端离线转写翻译

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: RS Caption 识别系统声音或麦克风输入，实时显示字幕和译文，也支持为音视频文件生成字幕。语音识别和翻译均在本机完成，翻译也可使用 OpenAI 兼容接口。
> L44: |SenseVoice Small (GPU)|语音识别|0.5 GB|1.0 GB|默认，速度快|
> L47: |Hy-MT2 1.8B|翻译|1.1 GB|2.1 GB|默认，支持 33 种语言|


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e98aa8ffb36f` · [字段定义](../../DATASET.md)*
