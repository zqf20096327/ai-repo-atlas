# WASasquatch/was-node-suite-comfyui

⭐ 1,921 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**为 ComfyUI 用户提供 824 个图像/视频/3D/语言模型节点的工作流工具包**

ComfyUI 自定义节点套件，提供 824 个节点，覆盖图像生成与采样、图像编辑、色彩与 HDR、蒙版与区域、滤镜图层、视频生成与修复、Three.js 3D 场景、提示词文本、语言模型与文档处理等类别，附带 169 个示例工作流。通过 git clone 或 Open Manager 安装到 ComfyUI 的 custom_nodes 目录，要求 ComfyUI 0.14.0+ 与 Python 3.10+；五个可选功能组需额外安装依赖后在 config.yaml 中开启。托管 API 通过环境变量读取密钥，工作流文件不携带密钥。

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

- 824 个节点覆盖图像、视频、3D、语言模型及节点间衔接
- 169 个可直接打开的示例工作流，标注所加载的模型与下载地址
- 默认零安装：仅 clone 即可用，可选组默认关闭
- 文件访问走 allowlist 校验，API 密钥经环境变量注入

## 适用场景

- 在 ComfyUI 里一站式完成生成、编辑、调色、剪辑到出片
- 接本地或托管语言模型做文档检索、聊天与 agent 工作流
- 用 Three.js 节点搭建 3D 场景并接入生成的模型资产
- 制作带蒙版、图层与 ControlNet 预处理的图像流水线

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **824 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L76: ## **Runs natively through ComfyUI**. No wrappers. _No Diffusers._
> L141: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/was-node-suite-comfyui 星数(近 18 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1895 --> 1923
    line [1897, 1898, 1899, 1902, 1903, 1904, 1905, 1906, 1905, 1908, 1910, 1912, 1918, 1916, 1917, 1918, 1919, 1921]
```

2026-11-17 1,897 → 2026-12-16 1,921（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f8a155cd3ff2` · [字段定义](../../DATASET.md)*
