# timoncool/LavaSR_portable_ru

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/timoncool/LavaSR_portable_ru) · [官网](https://github.com/timoncool/speech-studio) · 个人维护

**Windows 便携版语音增强工具：8-48kHz 升采样至 48kHz 并降噪**

LavaSR 语音增强模型的 Windows 便携封装，基于 Gradio 网页界面运行。功能包括采样率从 8-48kHz 升采样至 48kHz、背景噪声去除、批量处理与麦克风实时录音增强。通过 install.bat 一键安装、run.bat 启动，使用便携式 Python，所有缓存本地存放，不写入系统目录，可放 USB 移动使用。完全离线推理，支持 NVIDIA GPU（GTX 10xx 及更新）或 CPU，模型约 50MB、VRAM 占用约 500MB。项目已停止维护，作者指向后续项目 Speech Studio。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装的便携版：便携 Python + 本地缓存，不写入系统目录，可 USB 携带
- 100% 离线推理，支持 NVIDIA GTX 10xx+ GPU 或 CPU
- 支持文件批量处理与麦克风实时录音增强
- GPU 下约 5000 倍实时速度，CPU 约 60 倍

## 适用场景

- 把低采样率的旧录音提升到 48kHz
- 去除人声录音中的背景噪声
- 在无网环境下离线批量增强音频文件

## 场景标签

 · 领域:音频/语音处理工具

## 证据(README 行号)

> L6: **Портативное улучшение и суперразрешение аудио для Windows — LavaSR, установка в один клик, 100% офлайн.**
> L13: Портативная русская версия LavaSR — ультрабыстрой модели улучшения речи.
> L17: - **Повышение частоты дискретизации** — апсемплинг с 8-48 кГц до чистых 48 кГц

## 星数曲线

```mermaid
xychart-beta
    title "timoncool/LavaSR_portable_ru 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `91968bd85c59` · [字段定义](../../DATASET.md)*
