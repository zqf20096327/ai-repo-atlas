# CodeAlpCH/OfflineGPT-Standalone

⭐ 3 · Kotlin · 推送 2026-12-12 · [GitHub](https://github.com/CodeAlpCH/OfflineGPT-Standalone) · [官网](https://offlinegpt.tech/) · 个人维护

**本地离线运行的 Android AI 应用：模型在设备端完成推理**

独立分发的 Android AI 应用，不依赖 Google Play、无需账号与订阅，语言模型、图像生成、语音识别、语音合成、OCR 与文档处理均在设备端本地运行。模型默认存于应用私有存储，可选自定义文件夹或 SD 卡（此时需 MANAGE_EXTERNAL_STORAGE 权限，可随时撤销）。支持用户发起的模型下载、可选联网搜索及 OpenAI 兼容自定义 API 端点。仓库仅公开 18 个安全/隐私相关源码文件与 6 个测试套件供审查，完整源码未公开，官方 APK 提供 SHA-256 校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语言/图像生成/语音识别/TTS/OCR 全部设备端本地运行
- Snapdragon NPU 支持的图像生成
- 模型存储位置可控：应用私有存储/自定义文件夹/SD 卡
- 选择性源码透明：18 个源码文件、6 个测试套件、SHA-256 发布校验

## 适用场景

- 无网络环境下在 Android 设备上使用语言与图像生成
- 不希望对话数据上传云端的本地 AI 使用
- 通过 SHA-256 校验后侧载安装 APK 使用 AI 应用

## 场景标签

`AI 助手` `图像生成` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L15: OfflineGPT Standalone is an independent, local-first Android AI application built to run directly on your device—wi
> L19: - **Local-first AI architecture** — Language models, image generation (including Snapdragon NPU support), speech re

## 星数曲线

```mermaid
xychart-beta
    title "CodeAlpCH/OfflineGPT-Standalone 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b4e1637bb750` · [字段定义](../../DATASET.md)*
