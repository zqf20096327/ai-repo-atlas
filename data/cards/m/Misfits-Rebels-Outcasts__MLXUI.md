# Misfits-Rebels-Outcasts/MLXUI

⭐ 25 · Swift · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Misfits-Rebels-Outcasts/MLXUI) · [官网](https://connectcode.net/mlxui_local_llm_ai_browser.html) · 组织维护

**Apple Silicon 上的本地 MLX 模型浏览器：免终端运行本地 AI**

基于 SwiftUI 与 mlx-swift 的原生 macOS 应用，面向 Mac 用户屏蔽终端与 Python 依赖：浏览 mlx-community 模型目录、一键下载，并为聊天、ASR、TTS、OCR、图像处理等每类模型提供专用运行界面。支持以编号列表形式编写本地 AI 工作流（.cat 格式），经 Pipeline Runner 串联本地模型；聊天模型可把已安装的专用模型作为工具调用。App Store 提供安装包，源码构建需 Swift 6.3+，运行需 macOS 15+。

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

- 一键浏览/下载/运行 Hugging Face mlx-community 模型目录
- 每类模型有专用 Run UI（聊天、麦克风转写、语音选择、图片拖放）
- .cat 编号列表定义本地 AI 工作流，经 Pipeline Runner 运行
- 聊天模型可将已装专用模型（转写/OCR/语音/图像）作为工具调用

## 适用场景

- 不想碰终端在 Mac 上运行本地模型
- 把音频转写、摘要、保存串联成本地工作流反复执行
- 照片转 3D 网格、数字列预测、图片去噪上色等单模型任务

## 场景标签

`工作流自动化` `语音识别` `语音合成` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L14: MLXUI is the **SwiftUI user interface layer for MLX models** — a native macOS app built on
> L32: MLXUI replaces all of that with a single app. Browse by category (Chat & Text, Vision,

## 星数曲线

```mermaid
xychart-beta
    title "Misfits-Rebels-Outcasts/MLXUI 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-30"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-01 24 → 2026-12-30 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `397260302447` · [字段定义](../../DATASET.md)*
