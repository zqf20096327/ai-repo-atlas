# WASasquatch/was-node-suite-comfyui

⭐ 1,910 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**面向 ComfyUI 用户的 795 节点套件：图像/视频/3D/语言模型全流程**

为 ComfyUI 提供的 795 个节点扩展包，覆盖图像生成与采样、图像编辑、调色与 HDR、蒙版与区域、滤镜与图层、视频生成与剪辑修复、3D 与 Three.js 场景、提示词与文本、语言模型与 Llama-Index、文件数据集与文档导出、逻辑循环与应用构建等类别，并附带 156 个示例工作流。通过 git clone 或 Open Manager 安装到 ComfyUI custom_nodes 目录，要求 ComfyUI 0.14.0+ 与 Python 3.10+；四个可选组（llm、vector_stores、chroma、document_export）需另行安装依赖并在 config.yaml 中启用。语言模型/嵌入/工具节点可通过环境变量读取 API key 访问托管服务，也可完全本地运行（GGUF、Hugging Face 目录等）。MIT 许可。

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

- 795 个节点覆盖图像、视频、3D、语言模型及节点间衔接，含 156 个示例工作流
- 通过 ComfyUI 原生模型加载与内存管理运行 MiniMax H3、Kandinsky 6 等模型，支持 int8/W6A8/W4A8 量化
- 托管服务接入从环境变量读取 API key，工作流不携带 key；文件访问有白名单校验
- 默认无安装、无网络请求、无运行时包安装，可选组默认关闭

## 适用场景

- 在 ComfyUI 中一站式完成文生图、编辑、调色、视频生成与剪辑
- 用节点图接入本地或托管语言模型，构建检索、聊天与 agent 工作流
- 用 Three.js 节点搭建 3D 场景并与生成模型衔接
- 构建带逻辑、循环与应用界面的节点图程序

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **795 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L76: ## **Runs natively through ComfyUI**. No wrappers. _No Diffusers._
> L135: |Servers on your machine|Ollama · LM Studio · vLLM · llama.cpp server, plus any OpenAI-compatible endpoint in `con

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/was-node-suite-comfyui 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1876 --> 1913
    line [1888, 1879, 1895, 1894, 1892, 1896, 1897, 1898, 1899, 1902, 1903, 1904, 1905, 1906, 1905, 1908, 1910]
```

2026-11-02 1,888 → 2026-12-05 1,910（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3cce523e513f` · [字段定义](../../DATASET.md)*
