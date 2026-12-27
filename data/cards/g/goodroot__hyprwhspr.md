# goodroot/hyprwhspr

⭐ 1,314 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/goodroot/hyprwhspr) · [官网](https://hyprwhspr.com) · 个人维护

**Linux 全系统语音转文字听写工具，支持本地与云端模型**

面向 Linux 桌面的系统级听写工具：按热键录音后将语音转写为文本并自动粘贴到当前聚焦应用，支持 Wayland 与 X11（Hyprland、GNOME、KDE 等）。默认使用本地模型实现离线转写，模型常驻内存以缩短响应，可按需卸载释放显存；也支持通过 REST/WebSocket 调用云端或自建服务。提供五种录音模式、逐应用粘贴规则、词表覆盖、文件转写及 Nix/AUR/安装脚本等多种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线转写，数据不出本机；云服务为可选项
- 支持 Cohere Transcribe 2、Parakeet TDT V3、Whisper、Qwen3-ASR 等多个模型后端
- CPU 或 GPU（CUDA/Vulkan）运行，可在空闲时卸载模型释放显存
- Qwen3-ASR 支持中日韩等多语言，兼容 Whisper 模型可将语音翻译为英文

## 适用场景

- 在任意 Linux 应用中按热键口述输入文字
- 离线环境下进行隐私优先的语音转写
- 批量转写 WAV/MP3 音频文件或接入自有转写脚本

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Native speech-to-text for Linux - System-wide dictation on Wayland and X11
> L16: - **Offline and private** — Local transcription stays on your machine. Cloud is optional.
> L17: - **Best Local models 💎** — Cohere Transcribe 2, Parakeet TDT V3, Orukeet, Whisper and Qwen3-ASR.

## 星数曲线

```mermaid
xychart-beta
    title "goodroot/hyprwhspr 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1286 --> 1316
    line [1288, 1290, 1292, 1293, 1294, 1293, 1298, 1299, 1298, 1303, 1304, 1305, 1306, 1308, 1309, 1311, 1313, 1314, 1314]
```

2026-11-28 1,288 → 2026-12-27 1,314（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `23bb01f0e38e` · [字段定义](../../DATASET.md)*
