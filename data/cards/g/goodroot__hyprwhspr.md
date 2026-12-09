# goodroot/hyprwhspr

⭐ 1,293 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/goodroot/hyprwhspr) · [官网](https://hyprwhspr.com) · 个人维护

**Linux 系统级语音转文字听写工具，本地模型离线可用**

面向 Linux 桌面的系统级听写工具：按快捷键录音后将语音转写并自动粘贴到当前聚焦应用，支持 Wayland 与 X11（Hyprland、GNOME、KDE 等）。默认使用本地模型（Cohere Transcribe、Parakeet、Whisper、Qwen3-ASR 等），转写在本机完成，云端 API 可选；可在 CPU 或 NVIDIA/Vulkan GPU 上运行，支持按需卸载模型释放显存。提供五种录音模式、按应用规则的自动粘贴、词汇覆盖/提示词调整、文件转写 CLI，并配备 AUR 包、install.sh 脚本与 Nix flake 安装途径。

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

- 本地离线转写，数据留在本机，云端 API 可选
- 多本地模型后端：Cohere Transcribe、Parakeet、Whisper、Qwen3-ASR（支持中/日/韩）
- CPU（Nano 模型）与 CUDA/Vulkan GPU 加速，模型可按需卸载释放显存
- 五种录音模式、按应用自动粘贴规则与 WAV/MP3 文件转写 CLI

## 适用场景

- 在任何 Linux 应用中按快捷键口述输入文字
- 中文、日文、韩文等语音输入转写
- 批量转写本地 WAV/MP3 音频文件
- 通过自建服务器或 REST/WebSockets 接入转写服务

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Native speech-to-text for Linux - System-wide dictation on Wayland and X11
> L17: - **Local models** — Cohere Transcribe, Parakeet TDT V3, Orukeet, Whisper and Qwen3-ASR.

## 星数曲线

```mermaid
xychart-beta
    title "goodroot/hyprwhspr 星数(近 19 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 1272 --> 1296
    line [1276, 1275, 1274, 1276, 1279, 1280, 1283, 1284, 1286, 1287, 1288, 1289, 1288, 1290, 1292, 1293, 1294, 1293, 1293]
```

2026-11-10 1,276 → 2026-12-09 1,293（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `7db2c8d0349b` · [字段定义](../../DATASET.md)*
