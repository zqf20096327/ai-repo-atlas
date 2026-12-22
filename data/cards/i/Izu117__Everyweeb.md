# Izu117/Everyweeb

⭐ 14 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/Izu117/Everyweeb) · 个人维护 · 中文 README

**全本地漫画实时翻译工具：NVIDIA GPU 上读日中漫画**

面向 Chrome/Edge/Brave 用户的漫画翻译流水线：检测气泡（RT-DETR-v2 + Comic Text Detector）、OCR（Hayai OCR / ocr_ar_48px）、LaMa 修图、本地 LLM 翻译并重排字，全部在 127.0.0.1 回环运行、零云端调用。提供 MV3 浏览器扩展（5 页预取、章节预翻译、悬停查看原文的 Study Mode）与文件夹批量翻译 CLI。安装器按 GPU 架构与显存自动选择 PyTorch wheel、精度与 llama.cpp 后端（CUDA 或 Vulkan 回退）。README 仅描述 Windows 安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MV3 浏览器扩展实时翻译，支持长条懒加载与 canvas 阅读器
- 内置 llama-server 或对接 Ollama / LM Studio（仅回环地址）
- 8 种目标语言与逐系列章节术语表
- 按 sm_61 至 sm_120 自动配置的 GPU 兼容矩阵

## 适用场景

- 在浏览器里实时阅读日文/中文漫画并看译文
- 离线批量翻译本地漫画章节文件夹为 PNG
- 学习日语时用 Study Mode 对照原文与译文

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: **100% Local Live Manga Translator for NVIDIA GTX & RTX GPUs** — read Japanese and Chinese manga directly in Chrome,
> L44: - **100% Local & Private**: Every OCR, inpainting, and LLM step runs strictly on `127.0.0.1` (loopback-only). Zero 
> L48: - **GTX & RTX Auto-Profiles**: Automatically detects your NVIDIA GPU architecture (`sm_61` Pascal through `sm_120` 

## 星数曲线

```mermaid
xychart-beta
    title "Izu117/Everyweeb 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-22"]
    y-axis "stars" 5 --> 15
    line [6, 9, 12, 13, 14, 14]
```

2026-12-09 6 → 2026-12-22 14（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bf55294f924b` · [字段定义](../../DATASET.md)*
