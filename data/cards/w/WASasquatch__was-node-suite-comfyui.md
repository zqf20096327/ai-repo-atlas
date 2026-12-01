# WASasquatch/was-node-suite-comfyui

⭐ 1,905 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**ComfyUI 的 783 节点套件：图像/视频/3D/语言模型处理**

面向 ComfyUI 的节点扩展套件，提供 783 个节点与 145 个示例工作流，覆盖图像生成与采样、编辑、调色与 HDR、蒙版、滤镜图层、视频剪辑与修复、Three.js 3D 场景、提示词文本、语言模型与检索、文件与文档导出、逻辑循环等。通过 git clone 或 Open Manager 安装，直接运行于 ComfyUI 原生模型加载与显存管理，无 Diffusers 包装。语言模型/嵌入/工具节点支持托管 API 与本地服务，密钥从环境变量读取，默认不联网不装包。需 ComfyUI 0.14.0+ 与 Python 3.10+。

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

- 783 个节点覆盖图像、视频、3D、语言模型与它们之间的管线
- 145 个示例工作流，加载时自动提示缺失模型的下载地址
- 节点面板内直接显示前后对比与运行测量信息
- v2 兼容：220 个 v2 节点 id 中 213 个保持不变

## 适用场景

- 在 ComfyUI 内完成从写提示词到生成、编辑、调色、剪辑、配乐的整条视频管线
- 搭建本地语言模型问答与文档检索工作流
- 制作 3D 场景与生成模型结合的动画
- 批量处理蒙版、滤镜与图像修复任务

## 场景标签

`图像生成` `图像视频处理` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **783 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L141: ## Install
> L151: Requires **ComfyUI 0.14.0+** and **Python 3.10+**. That is the whole basic default install.

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/was-node-suite-comfyui 星数(近 17 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-01"]
    y-axis "stars" 1877 --> 1907
    line [1883, 1886, 1887, 1888, 1879, 1895, 1894, 1892, 1896, 1897, 1898, 1899, 1902, 1903, 1904, 1905, 1905]
```

2026-10-29 1,883 → 2026-12-01 1,905（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a2ce6e0135ee` · [字段定义](../../DATASET.md)*
