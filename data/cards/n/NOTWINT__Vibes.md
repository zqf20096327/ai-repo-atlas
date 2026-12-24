# NOTWINT/Vibes

⭐ 8 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/NOTWINT/Vibes) · 个人维护

**Windows 离线语音视觉桌面操作助手，本地运行**

面向 Windows 11 的离线桌面操作器：内置 Faster-Whisper 语音识别、OpenWakeWord 唤醒词与 WinRT OCR，结合 Win32 FastPath 执行系统音量、窗口、应用控制，默认全本地运行、不经云端串流屏幕。slim 离线包开箱可用，可选组件（YOLOv11 摄像头感知、MediaPipe 手势、Playwright 网页自动化、CUDA 加速、本地 VLM 屏幕推理）从源码或构建脚本添加。单 GPU 显存 4GB 或纯 CPU int8 均可运行，许可证为 GNU GPLv3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置离线语音识别（Faster-Whisper base.en int8）与唤醒词（OpenWakeWord）
- <30ms Win32 FastPath 执行音量/窗口/应用控制
- WinRT OCR 屏幕取词、区域截图求解与本地 RAG 笔记工具
- 可选接入本地 VLM（LM Studio / Ollama）做多模态屏幕推理

## 适用场景

- 断网环境下用语音操控 Windows 音量、窗口与应用
- 本地截屏文字提取与脱敏的屏幕问答
- 摄像头防偷窥与隔空手势控制（可选组件）

## 场景标签

`语音识别` `OCR` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Vibes v8.4.0 — Offline-First Windows Desktop Voice & Vision Operator
> L18: - **Offline Speech-to-Text:** Bundled `Faster-Whisper` (`base.en` `int8`) with studio mic conditioning and automati
> L21: - **0-VRAM WinRT OCR:** **Scouter Eyes** screen text extraction, **Snip-to-Solve** region capture, and floating **S

## 星数曲线

```mermaid
xychart-beta
    title "NOTWINT/Vibes 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 3 --> 9
    line [4, 6, 8, 8]
```

2026-12-18 4 → 2026-12-24 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fd4b6447f571` · [字段定义](../../DATASET.md)*
