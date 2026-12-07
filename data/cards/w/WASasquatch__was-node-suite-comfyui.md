# WASasquatch/was-node-suite-comfyui

⭐ 1,910 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**ComfyUI 的 807 节点套件：图像/视频/3D/语言模型生成与处理**

面向 ComfyUI 用户的节点扩展包，含 807 个节点与 161 个示例工作流，覆盖图像生成与采样、图像编辑、调色与 HDR、遮罩、滤镜与图层、视频生成与剪辑修复、Three.js 3D 场景、提示词与文本、语言模型与检索（Llama-Index）、文件与数据集、逻辑与循环等。通过 git clone 或 Open Manager 安装，原生运行于 ComfyUI 0.14.0+ 与 Python 3.10+，四个可选组（llm、vector_stores、chroma、document_export）需额外安装依赖。MIT 许可，v2 工作流可迁移加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 807 个节点覆盖图像、视频、3D、语言模型全流程
- 161 个示例工作流，每个节点带输入输出与工具提示文档
- 新模型原生运行于 ComfyUI 自身加载与内存管理，支持 int8/W6A8/W4A8 量化
- 默认无额外安装、无网络请求，文件访问走 allowlist 检查

## 适用场景

- 在 ComfyUI 中一站完成文生图、编辑、调色与放大
- 用 Prompt Timeline 与分段生成制作长视频
- 通过本地或托管语言模型节点搭建检索与对话工作流
- 构建 Three.js 3D 场景并接入生成的模型与网格

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **807 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L20: **Image generation and sampling**
> L64: **Language models and Llama-Index**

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `30d2945ec221` · [字段定义](../../DATASET.md)*
