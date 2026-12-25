# goodroot/hyprwhspr

⭐ 1,313 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/goodroot/hyprwhspr) · [官网](https://hyprwhspr.com) · 个人维护

**Linux 系统级语音转文字听写工具，本地离线优先**

面向 Linux 用户的系统级听写工具：按热键录音，松开后将语音转录为文本并粘贴到当前焦点应用，支持 Wayland 与 X11、GNOME/KDE/Hyprland 等桌面。默认使用本地模型（离线运行、数据不出本机），可选云端 API 或自建服务器。提供五种录音模式、逐应用粘贴规则、词替换与提示词、文件转录 CLI、状态栏可视化组件等。安装依赖 Python 3.11-3.15 与剪贴板/窗口工具，提供 AUR、install.sh 脚本、git 源码与 Nix flake 四种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型转录离线运行，云端 API 可选
- 支持 Cohere Transcribe 2、Parakeet、Whisper、Qwen3-ASR 等多个本地模型
- CPU 或 GPU（CUDA/Vulkan）运行，可按需卸载模型释放显存
- 五种录音模式与逐应用自动粘贴规则

## 适用场景

- 在任意 Linux 应用中按热键语音输入文字
- 离线环境下私密地做语音转写
- 转录 WAV/MP3 音频文件到文本

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Native speech-to-text for Linux - System-wide dictation on Wayland and X11
> L16: - **Offline and private** — Local transcription stays on your machine. Cloud is optional.

## 星数曲线

```mermaid
xychart-beta
    title "goodroot/hyprwhspr 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1286 --> 1315
    line [1288, 1289, 1288, 1290, 1292, 1293, 1294, 1293, 1298, 1299, 1298, 1303, 1304, 1305, 1306, 1308, 1309, 1311, 1313]
```

2026-11-26 1,288 → 2026-12-25 1,313（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e351eb8220cc` · [字段定义](../../DATASET.md)*
