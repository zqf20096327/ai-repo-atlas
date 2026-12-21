# Misfits-Rebels-Outcasts/MLXUI

⭐ 25 · Swift · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Misfits-Rebels-Outcasts/MLXUI) · [官网](https://connectcode.net/mlxui_local_llm_ai_browser.html) · 组织维护

**在 Apple Silicon Mac 上可视化浏览、安装与运行 MLX 本地模型的桌面应用**

基于 SwiftUI 与 mlx-swift 的原生 macOS 应用，为 MLX 模型提供图形化界面：从 Hugging Face mlx-community 精选目录一键下载模型，并按模型类型提供专属运行界面（聊天、ASR 转写、TTS、OCR 等）。内置 mlx-workflow 文本化 AI 工作流，以编号列表描述 DAG 管道并由 Pipeline Runner 执行，全部在本地运行。无模型时聊天页提供下载指引；面向不想使用终端的 Mac 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览/按硬件筛选/一键下载 mlx-community 模型目录，每类模型有专属 Run UI
- mlx-workflow：编号列表形式描述本地模型 DAG 管道，可用 git diff
- 聊天模型可调用已安装的专用模型作为工具（转写、OCR、生图、深度估计等）
- 支持 Redact 隐私脱敏、Align 强制对齐出字幕（CSV/SRT/WebVTT）等模型行

## 适用场景

- 不打开终端即可在 Mac 上试用本地 MLX 模型
- 把每周重复的本地任务（转写→摘要→保存）固化为一键工作流
- 为音频生成字幕或对转录做词级对齐
- 本地文本脱敏后再交给其他工具处理

## 场景标签

`工作流自动化` `语音识别` `语音合成` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L14: MLXUI is the **SwiftUI user interface layer for MLX models** — a native macOS app built on
> L32: MLXUI replaces all of that with a single app. Browse by category (Chat & Text, Vision,
> L76: MLXUI runs these readable `.cat` workflows through its **Pipeline Runner**, so the models you

## 星数曲线

```mermaid
xychart-beta
    title "Misfits-Rebels-Outcasts/MLXUI 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-21"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-22 24 → 2026-12-21 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d0fe81334547` · [字段定义](../../DATASET.md)*
