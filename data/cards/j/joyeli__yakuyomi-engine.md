# joyeli/yakuyomi-engine

⭐ 10 · Kotlin · GPL-3.0 · 推送 2026-11-02 · [GitHub](https://github.com/joyeli/yakuyomi-engine) · 个人维护 · 中文 README

**Android 端漫画翻译引擎：本地检测/OCR/去字，云端 LLM 翻译**

面向 Android 应用开发者的漫画翻译库，五段流水线中检测（DBNet）、OCR、文字去除（BoxFill/AOT-GAN）与排版均在设备上以 NCNN/CPU 运行，仅翻译环节调用云端 LLM（OpenAI 兼容接口，默认 DeepSeek）。以 `translatePage` 单一调用暴露 API，模型不打包、由用户自选文件夹提供或自动下载；约 20 个参数可配置。目标是手机上的速度而非极致质量，翻译失败时保留原文。本仓库是引擎库而非可安装应用，阅读器 Yakuyomi（mihon fork）单独发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测/OCR/去字/排版全部在设备端 NCNN CPU 上运行，无需 ONNX Runtime 与 GPU
- 文字去除提供 BoxFill 与 AOT-GAN AI 重建两种模式，可在翻译等待期隐藏计算
- 页内与跨页两层并发流水线，跨页约达 2 倍顺序速率
- Provider、模型、API base、key、语言对均可配置（bring your own key/model）

## 适用场景

- 把漫画翻译能力集成进自己的 Android 阅读应用
- 下载漫画时后台翻译、边读边看实时翻译
- 只需夜间护眼功能时可单独使用 nightread 模块，不需翻译

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: On-device detection, OCR and text removal (all on NCNN), plus cloud-LLM translation. Japanese to Traditional Chinese
> L22: Yakuyomi translates manga pages. Four of the five stages run on the device (NCNN for detection, OCR and text remova
> L63: - **Translation** — a cloud LLM with the line-numbered protocol from manga-image-translator. Any OpenAI-compatible 

## 星数曲线

```mermaid
xychart-beta
    title "joyeli/yakuyomi-engine 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7509b4fae16f` · [字段定义](../../DATASET.md)*
