# WASasquatch/was-node-suite-comfyui

⭐ 1,929 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**ComfyUI 的 861 节点套件：图像/视频/3D/语言模型工作流**

面向 ComfyUI 用户的节点扩展包，提供 861 个节点与 186 个示例工作流，覆盖图像生成采样、图像编辑、调色与 HDR、蒙版与图层、ControlNet 预处理器、视频生成与剪辑、Three.js 3D 场景、提示词文本、语言模型与 Llama-Index、文件与文档导出、逻辑循环等。通过 git clone 安装到 ComfyUI custom_nodes，需要 ComfyUI 0.14.0+ 与 Python 3.10+；五个可选组（llm、vector_stores 等）需另装依赖并在 config.yaml 开启。托管 API 密钥通过环境变量读取，不写入工作流文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 861 个节点、186 个示例工作流，覆盖图像到视频到 3D 的完整流程
- MiniMax H3、Kandinsky 6 等模型原生运行于 ComfyUI 自身的加载与显存管理，支持 int8/W4A8 量化
- 语言模型节点接入 13 家托管 API 及本地 Ollama/LM Studio/vLLM/llama.cpp
- 默认零安装零联网，节点文件读取走 allowlist 检查

## 适用场景

- 在 ComfyUI 里搭建文生图、修图到成片输出的一条龙工作流
- 用语言模型节点在本地或托管 API 上做文档问答与 agent 流程
- 批量制作配乐节拍对齐的音乐视频或广告短片
- 构建 Three.js 3D 场景并接入生成的模型与网格

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **861 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L76: ## **Runs natively through ComfyUI**. No wrappers. _No Diffusers._
> L141: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/was-node-suite-comfyui 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 1900 --> 1931
    line [1902, 1903, 1904, 1905, 1906, 1905, 1908, 1910, 1912, 1918, 1916, 1917, 1918, 1919, 1921, 1922, 1924, 1926, 1928, 1929]
```

2026-11-25 1,902 → 2026-12-24 1,929（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e78d5351e029` · [字段定义](../../DATASET.md)*
