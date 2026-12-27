# Misfits-Rebels-Outcasts/MLXUI

⭐ 25 · Swift · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Misfits-Rebels-Outcasts/MLXUI) · [官网](https://connectcode.net/mlxui_local_llm_ai_browser.html) · 组织维护

**给 Mac 用户的 MLX 本地模型图形浏览器与工作流运行器**

基于 SwiftUI 与 mlx-swift 的原生 macOS 应用，面向不想使用终端/Python 的用户：从 Hugging Face mlx-community 目录浏览、一键下载并按模型类型（聊天、视觉、OCR、语音转文字、TTS、嵌入等）以专属界面运行本地模型。内置 mlx-workflow 管道运行器，可用编号列表把本地模型串成有向无环工作流；聊天可把已安装的专家模型作为工具调用。限制：仅限 Apple Silicon，需 macOS 15+，源码构建需 Swift 6.3+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 SwiftUI 图形界面浏览、一键下载并运行 MLX 社区模型
- mlx-workflow：以编号列表描述的本地 AI 工作流（DAG），经 Pipeline Runner 运行
- 聊天模型可调用已安装专家模型作工具（转录/OCR/TTS/翻译/深度等）
- 支持 3D 网格重建、时序预测、强制对齐、脱敏等模型类型的专属 Run 界面

## 适用场景

- 在 Mac 上免终端地浏览、安装并试用本地 MLX 模型
- 把音频转写、摘要、导出等重复流程固化为本地工作流按钮
- 为 OCR、TTS、翻译、脱敏等任务准备专属运行界面

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: MLXUI is the **SwiftUI user interface layer for MLX models** — a native macOS app built on
> L17: from Hugging Face's `mlx-community`, downloads
> L76: MLXUI runs these readable `.cat` workflows through its **Pipeline Runner**, so the models you

## 星数曲线

```mermaid
xychart-beta
    title "Misfits-Rebels-Outcasts/MLXUI 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-27"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-28 24 → 2026-12-27 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3cab8d6f644f` · [字段定义](../../DATASET.md)*
