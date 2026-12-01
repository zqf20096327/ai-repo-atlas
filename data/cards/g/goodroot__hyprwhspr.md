# goodroot/hyprwhspr

⭐ 1,290 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/goodroot/hyprwhspr) · [官网](https://hyprwhspr.com) · 个人维护

**Linux 全系统语音听写工具：按热键把语音转文字粘贴到任意应用**

面向 Linux 桌面的系统级语音转文字工具，覆盖 Wayland 与 X11（Hyprland、GNOME、KDE 等）。本地模型（Cohere Transcribe、Parakeet、Whisper、Qwen3-ASR 等）转录在本机进行，云 API 可选；支持 CPU/GPU（onnx-asr、CUDA、Vulkan）、模型按需卸载、五种录音模式、自动粘贴到焦点应用并支持按应用规则、词表覆盖与填充词移除、文件转录及脚本管道。提供 AUR 包、安装脚本、Nix flake 与一组 CLI 命令；需 systemd、Python 3.11-3.15 及剪贴板/输入注入工具。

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

- 本地模型离线转录，云 API 可选
- 支持 Parakeet（onnx-asr CPU）与 CUDA/Vulkan GPU 加速
- 五种录音模式与逐应用自动粘贴规则
- Qwen3-ASR 支持中日韩等多语言，Whisper 模型可做语音译英

## 适用场景

- 按 Super+Alt+D 在任意应用中用语音输入文字
- 无网络或需隐私的环境下离线转录
- 批量转录 WAV/MP3 文件或接入自己的文本处理脚本

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Native speech-to-text for Linux - System-wide dictation on Wayland and X11
> L17: - **Local models** — Cohere Transcribe, Parakeet TDT V3, Orukeet, Whisper and Qwen3-ASR.

## 星数曲线

```mermaid
xychart-beta
    title "goodroot/hyprwhspr 星数(近 22 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-01"]
    y-axis "stars" 1253 --> 1293
    line [1259, 1263, 1266, 1267, 1268, 1256, 1275, 1276, 1275, 1274, 1276, 1279, 1280, 1283, 1284, 1286, 1287, 1288, 1289, 1288, 1290, 1290]
```

2026-10-29 1,259 → 2026-12-01 1,290（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `e29b17848b56` · [字段定义](../../DATASET.md)*
