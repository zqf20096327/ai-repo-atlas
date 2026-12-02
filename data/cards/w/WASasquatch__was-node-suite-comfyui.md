# WASasquatch/was-node-suite-comfyui

⭐ 1,906 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**给 ComfyUI 用户的 790 节点套件：图像/视频/3D/语言模型一站式工作流**

面向 ComfyUI 平台的节点扩展包，含 790 个节点与 151 个示例工作流，覆盖图像生成与采样、图像编辑、调色与 HDR、遮罩与主体分割、滤镜与图层、MiniMax H3 与 Kandinsky 6 视频、视频剪辑修复、Three.js 3D 场景、提示词文本工具，以及基于 Llama-Index 的本地与托管语言模型节点。默认零安装依赖、不发起网络请求，文件访问走白名单，新模型走 ComfyUI 原生模型加载并支持 int8/W6A8/W4A8 量化。要求 ComfyUI 0.14.0+ 与 Python 3.10+，通过 git clone 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 790 个节点、151 个示例工作流，覆盖图像/视频/3D/语言模型全流程
- 本地语言模型节点（GGUF、Hugging Face 文件夹、Qwen3/Gemma）与 Llama-Index 集成
- 新模型以原生方式运行，支持 int8、W6A8、W4A8 量化
- 默认无网络请求、无运行时安装，文件访问白名单校验

## 适用场景

- 在 ComfyUI 里搭建从提示词到成片的图像/视频生成管线
- 做遮罩、调色、滤镜、图层等图像处理与预处理
- 用节点图接入本地或托管语言模型做文档问答与 agent

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **790 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L64: **Language models and Llama-Index**
> L91: Write it with a language model, generate it, edit it, grade it, film it, upscale it, cut it to

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/was-node-suite-comfyui 星数(近 16 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02"]
    y-axis "stars" 1877 --> 1908
    line [1886, 1887, 1888, 1879, 1895, 1894, 1892, 1896, 1897, 1898, 1899, 1902, 1903, 1904, 1905, 1906]
```

2026-10-30 1,886 → 2026-12-02 1,906（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `0378bc505755` · [字段定义](../../DATASET.md)*
