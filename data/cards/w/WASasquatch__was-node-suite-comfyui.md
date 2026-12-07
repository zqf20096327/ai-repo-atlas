# WASasquatch/was-node-suite-comfyui

⭐ 1,910 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**ComfyUI 的 807 节点套件：图像/视频/3D/语言模型全流程**

面向 ComfyUI 用户的节点扩展包，提供 807 个节点与 161 个示例工作流，覆盖图像生成与采样、图像编辑、调色与 HDR、遮罩、滤镜与图层、视频生成剪辑、Three.js 3D 场景、提示词与文本、语言模型接入（本地与托管 API）、文件与文档处理、逻辑循环等。通过 git clone 或 Open Manager 安装到 ComfyUI custom_nodes，需 ComfyUI 0.14.0+ 与 Python 3.10+；四个可选功能组（llm、vector_stores、chroma、document_export）需额外装依赖并在 config.yaml 开启。MIT 许可，默认无额外安装、无网络请求。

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

- 807 个节点、161 个示例工作流，覆盖生成到成片流程
- 语言模型节点支持本地 GGUF/Hugging Face 与 13 家托管 API
- MiniMax H3、Kandinsky 6 等模型经 ComfyUI 原生加载，支持 int8/W4A8 量化
- 默认零安装、零外发请求，节点面板直接显示前后对比与运行数据

## 适用场景

- 在 ComfyUI 内完成文生图、编辑、调色、 upscale 到视频剪辑的全流程
- 用本地模型（如 Qwen3 4B）在节点图中搭建文档问答与 agent
- 制作 Three.js 3D 场景并接入生成的模型与网格
- 构建带循环、开关与数值逻辑的节点应用

## 场景标签

`图像生成` `视频生成` `图像视频处理` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L3: **807 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L64: **Language models and Llama-Index**
> L135: |Servers on your machine|Ollama · LM Studio · vLLM · llama.cpp server, plus any OpenAI-compatible endpoint in `con

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/was-node-suite-comfyui 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 1876 --> 1913
    line [1879, 1895, 1894, 1892, 1896, 1897, 1898, 1899, 1902, 1903, 1904, 1905, 1906, 1905, 1908, 1910, 1910]
```

2026-11-07 1,879 → 2026-12-07 1,910（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b018ff0e365c` · [字段定义](../../DATASET.md)*
