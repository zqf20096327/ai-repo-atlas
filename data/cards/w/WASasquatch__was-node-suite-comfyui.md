# WASasquatch/was-node-suite-comfyui

⭐ 1,922 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**ComfyUI 的 837 节点扩展包：图像/视频/3D/语言模型流水线**

为 ComfyUI 提供的节点套件，包含 837 个节点与 175 个示例工作流，覆盖图像生成与采样、图像编辑、调色与 HDR、遮罩与区域、滤镜与图层、视频生成与剪辑、Three.js 3D 场景、提示词与文本、语言模型与 LlamaIndex、文件与文档、逻辑循环等类别。通过 git clone 或 Open Manager 安装到 ComfyUI custom_nodes 目录运行，要求 ComfyUI 0.14.0+ 与 Python 3.10+。五个可选功能组（llm、vector_stores 等）需另装依赖并在 config.yaml 中开启。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 837 个节点、175 个示例工作流，覆盖图像/视频/3D/语言模型流水线
- 原生运行于 ComfyUI，不经过 Diffusers 包装
- 语言模型、嵌入与工具节点可接十余家托管 API 与本地服务器（Ollama/LM Studio/vLLM/llama.cpp）
- 默认零安装零联网，可选组需手动开启

## 适用场景

- 在 ComfyUI 内完成从提示词到视频成片的完整流水线
- 用本地语言模型在工作流中做文档问答与聊天
- 图像后期：调色、LUT、遮罩、图层与 ControlNet 预处理
- Three.js 节点中渲染生成的 3D 模型与场景

## 场景标签

`图像生成` `视频生成` `文档问答` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **837 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L126: The pack's language model, embedding and tool nodes reach hosted APIs with a key read from an
> L141: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/was-node-suite-comfyui 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1895 --> 1924
    line [1897, 1898, 1899, 1902, 1903, 1904, 1905, 1906, 1905, 1908, 1910, 1912, 1918, 1916, 1917, 1918, 1919, 1921, 1922]
```

2026-11-18 1,897 → 2026-12-17 1,922（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `cd1eab3c42b2` · [字段定义](../../DATASET.md)*
