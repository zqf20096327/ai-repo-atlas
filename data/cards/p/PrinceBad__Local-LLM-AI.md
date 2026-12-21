# PrinceBad/Local-LLM-AI

⭐ 21 · Kotlin · MIT · 推送 2026-11-13 · [GitHub](https://github.com/PrinceBad/Local-LLM-AI) · [官网](https://github.com/PrinceBad/Local-LLM-AI/releases) · 个人维护

**Android 离线端侧 LLM 客户端，本地运行 Qwen/Gemma 等模型**

基于 Google AI Edge LiteRT-LM 引擎与 Jetpack Compose (Material 3) 构建的 Android 应用，在手机端离线运行 0.6B–4B 参数的 LLM。内置 10 个模型预设，按 NPU（Qualcomm Hexagon）→ Vulkan GPU → 大核 CPU 的三层执行瀑布调度推理，支持流式输出、思维链折叠展示、离线 OCR（Google ML Kit）、PDF/图片/视频输入与推测解码。模型权重不随 APK 分发，需应用内下载或侧载（343 MB–3.7 GB）。要求 4 GB+ 内存（推荐 6 GB+）。提供 GitHub Releases 的 APK 下载，也可用 Java 17 + Android SDK 自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 10 个移动端模型预设（Qwen 3/2.5、SmolLM2、Gemma 4 等）
- NPU → Vulkan GPU → 大核 CPU 三层执行瀑布与 GPU 失败自动降级 CPU
- 离线 OCR、PDF 分页渲染、视频关键帧采样等多模态输入
- 后台下载服务支持 HTTP 206 断点续传与 SHA-256 校验

## 适用场景

- 在无网络环境下本地运行对话式 AI
- 离线提取图片/PDF 中的文字（OCR）
- 用支持视觉的模型分析本地图片与视频
- 按设备内存与性能选择合适规模的本地模型

## 场景标签

`多模态` `OCR` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: Local LLM/AI is a high-fidelity, modern Android client designed to provide a completely private, offline, and secur
> L13: > Local LLM/AI executes AI models entirely on your physical mobile device. Running on-device models is resource-int

## 星数曲线

```mermaid
xychart-beta
    title "PrinceBad/Local-LLM-AI 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-18", "2026-12-21"]
    y-axis "stars" 15 --> 22
    line [16, 17, 18, 19, 20, 21, 21]
```

2026-11-22 16 → 2026-12-21 21（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d28c0f08e453` · [字段定义](../../DATASET.md)*
