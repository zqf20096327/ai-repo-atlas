# Misfits-Rebels-Outcasts/MLXUI

⭐ 25 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Misfits-Rebels-Outcasts/MLXUI) · [官网](https://connectcode.net/mlxui_local_llm_ai_browser.html) · 组织维护

**Mac 用户的 MLX 本地模型可视化浏览器与工作流运行器**

基于 SwiftUI 与 mlx-swift 的原生 macOS 应用，用户无需终端或 Python 即可浏览、下载并运行 Apple Silicon 上的本地 MLX 模型；内置按类别（对话、视觉、OCR、语音、嵌入）组织的 mlx-community 模型目录，每种模型类型提供专用运行界面。另支持以编号列表形式书写的 .cat 文本工作流，通过 Pipeline Runner 串联本地模型（转录、摘要、图像编辑、3D 重建、预测等）。从源码构建需 Swift 6.3+，应用需 macOS 15+。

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

- 一键浏览并安装 Hugging Face mlx-community 模型目录，按硬件内存过滤
- 每种模型类型提供专用 Run 界面（聊天、麦克风转写、语音选择、图像投放）
- 以编号列表编写的 .cat 本地 AI 工作流，经 Pipeline Runner 运行，可用 git diff
- 支持 3D 网格重建（TRELLIS.2）、数值预测（Chronos-2）、结构化抽取（NuExtract3）等模型

## 适用场景

- 在 Mac 上不开终端就能下载并试用本地 MLX 模型
- 把每周重复的音频转写+摘要流程做成可一键运行的工作流
- 照片转 3D 模型、黑白照片上色、旧录音降噪等本地处理
- 敏感文本脱敏（Redact）与语音对齐字幕制作（Align）

## 场景标签

`工作流自动化` `语音识别` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L14: MLXUI is the **SwiftUI user interface layer for MLX models** — a native macOS app built on
> L32: MLXUI replaces all of that with a single app. Browse by category (Chat & Text, Vision,
> L78: MLXUI runs these readable `.cat` workflows through its **Pipeline Runner**, so the models you

## 星数曲线

```mermaid
xychart-beta
    title "Misfits-Rebels-Outcasts/MLXUI 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-04 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c7f8a0ee57c8` · [字段定义](../../DATASET.md)*
