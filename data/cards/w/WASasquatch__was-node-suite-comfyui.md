# WASasquatch/was-node-suite-comfyui

⭐ 1,918 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**ComfyUI 的 817 节点套件：图像/视频/3D/语言模型工作流工具集**

面向 ComfyUI 的节点扩展包，包含 817 个节点与 165 个示例工作流，覆盖图像生成与采样、图像编辑、调色与 HDR、蒙版与主体分割、图层与 PSD/TIFF、ControlNet 预处理、视频剪辑与修复、Three.js 3D 场景、提示词文本、语言模型（本地/托管，基于 Llama-Index）、文件与数据集、逻辑循环等。通过 git clone 或 Open Manager 安装，需 ComfyUI 0.14.0+ 与 Python 3.10+；四个可选功能组（llm、vector_stores、chroma、document_export）需另装依赖。默认不联网、不装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 817 个节点覆盖生成、编辑、调色、蒙版、视频、3D、语言模型等环节
- 165 个示例工作流，加载时自动提示缺失模型的下载地址
- 语言模型节点支持本地（Ollama/LM Studio/vLLM/llama.cpp/GGUF）与 13 家托管 API
- v2 工作流兼容：220 个节点 id 中 213 个保持不变

## 适用场景

- 在 ComfyUI 内完成从提示词、生成、编辑到剪辑出片的完整流程
- 用节点图搭建本地语言模型聊天、检索与 agent 应用
- 为图像生成准备蒙版、ControlNet 预处理与训练集标注
- 用 Three.js 节点搭 3D 场景并接入生成模型输出

## 场景标签

`图像生成` `图像视频处理` `目标检测` · 领域:内容生成

## 证据(README 行号)

> L3: **817 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L64: **Language models and Llama-Index**
> L141: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/was-node-suite-comfyui 星数(近 16 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1890 --> 1920
    line [1892, 1896, 1897, 1898, 1899, 1902, 1903, 1904, 1905, 1906, 1905, 1908, 1910, 1912, 1918, 1918]
```

2026-11-12 1,892 → 2026-12-11 1,918（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `cfadf032a8a7` · [字段定义](../../DATASET.md)*
