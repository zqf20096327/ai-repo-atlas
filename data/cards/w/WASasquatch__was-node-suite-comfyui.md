# WASasquatch/was-node-suite-comfyui

⭐ 1,916 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**ComfyUI 的 824 节点套件：图像/视频/3D/语言模型全流程节点**

面向 ComfyUI 用户的节点扩展包，提供 824 个节点覆盖图像生成与采样、图像编辑、调色与 HDR、蒙版、滤镜与图层、视频生成与剪辑、Three.js 3D 场景、提示词与文本、语言模型接入（本地与托管）、文件与文档导出、逻辑循环等类别，附带 165+ 示例工作流。默认仅 git clone 即可安装，可选功能组需单独装依赖；托管 API key 通过环境变量读取，不写入工作流文件。需 ComfyUI 0.14.0+ 与 Python 3.10+。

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

- 824 个节点、165+ 示例工作流，覆盖生成、编辑、调色、剪辑全流程
- 本地模型节点支持 GGUF、Hugging Face 目录及已加载的 Qwen3/Gemma
- 托管服务通过环境变量读取 key，工作流不携带密钥
- v2 工作流载入时自动迁移设置（220 个 v2 节点 id 中 213 个保留）

## 适用场景

- 在 ComfyUI 内完成从提示词、生成、编辑到配乐输出的完整流程
- 接入本地或托管语言模型做检索、对话与 agent 节点
- 用 Three.js 节点搭建 3D 场景并与生成模型结合
- 批量处理图片滤镜、蒙版、图层与 PSD/TIFF 文件

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **824 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L64: **Language models and Llama-Index**
> L126: The pack's language model, embedding and tool nodes reach hosted APIs with a key read from an

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/was-node-suite-comfyui 星数(近 15 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1894 --> 1920
    line [1896, 1897, 1898, 1899, 1902, 1903, 1904, 1905, 1906, 1905, 1908, 1910, 1912, 1918, 1916]
```

2026-11-13 1,896 → 2026-12-12 1,916（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `89c0b34f07ab` · [字段定义](../../DATASET.md)*
