# WASasquatch/was-node-suite-comfyui

⭐ 1,924 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**ComfyUI 的 838 节点工具包：图像/视频/3D/语言模型全流程**

面向 ComfyUI 用户的节点套件，提供 838 个节点覆盖图像生成与采样、图像编辑、调色与 HDR、蒙版、滤镜图层、视频生成与剪辑、Three.js 3D 场景、提示词文本、语言模型与文档处理等，并附带 177 个示例工作流。通过 ComfyUI 原生模型加载运行 MiniMax H3、Kandinsky 6 等模型，默认不安装额外包、不发起网络请求，五个可选功能组需手动开启。安装要求 ComfyUI 0.14.0+ 与 Python 3.10+。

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

- 838 个节点覆盖图像、视频、3D、语言模型与工作流编排
- 177 个示例工作流，加载时按需提示下载缺失模型文件
- 本地与托管语言模型接入，含 Ollama/vLLM/llama.cpp 服务器与 OpenAI 兼容端点
- MIT 许可，默认无网络请求、文件访问经 allowlist 检查

## 适用场景

- 在 ComfyUI 中一站式完成文生图、编辑、调色、生成视频与剪辑出片
- 用节点图搭建带记忆、检索与工具的语言模型对话应用
- 通过 Three.js 节点在 ComfyUI 里搭建 3D 场景与 blockout
- 从文档与素材构建带训练集校验的数据处理流程

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **838 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L126: The pack's language model, embedding and tool nodes reach hosted APIs with a key read from an
> L141: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/was-node-suite-comfyui 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1896 --> 1926
    line [1898, 1899, 1902, 1903, 1904, 1905, 1906, 1905, 1908, 1910, 1912, 1918, 1916, 1917, 1918, 1919, 1921, 1922, 1924, 1924]
```

2026-11-20 1,898 → 2026-12-19 1,924（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `49fedfd9fcca` · [字段定义](../../DATASET.md)*
