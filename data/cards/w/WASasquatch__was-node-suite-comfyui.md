# WASasquatch/was-node-suite-comfyui

⭐ 1,928 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**面向 ComfyUI 用户的 851 节点图像/视频/3D/语言模型工作流套件**

为 ComfyUI 提供的节点扩展包，包含 851 个节点与 182 个示例工作流，覆盖图像生成与采样、图像编辑、调色与 HDR、蒙版、滤镜与图层、视频生成与剪辑、Three.js 3D 场景、提示词文本、语言模型与文档处理等。新模型（MiniMax H3、Kandinsky 6 等）通过 ComfyUI 原生模型加载与内存管理运行，支持 int8/W6A8/W4A8 量化；语言模型节点可经 API key 环境变量接入多家托管服务或本地运行时。默认仅克隆即用，五个可选功能组需另装依赖。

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

- 851 个节点、182 个示例工作流，覆盖图像到视频到 3D 的完整流水线
- 新模型以 ComfyUI 原生加载方式运行，支持 int8/W6A8/W4A8 量化
- 语言模型节点可接入托管 API 或本地运行时，API key 只经环境变量读取
- 默认零安装零外联，文件访问经白名单校验

## 适用场景

- 在 ComfyUI 中一站式完成图像生成、编辑、调色与视频剪辑
- 用本地或托管语言模型在节点图内构建检索问答与 Agent
- 通过节点图搭建 3D 场景与生成模型联动
- 制作与歌曲节拍对齐的音乐视频或分段时间轴长视频

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **851 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L64: **Language models and Llama-Index**
> L91: Write it with a language model, generate it, edit it, grade it, film it, upscale it, cut it to

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/was-node-suite-comfyui 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1900 --> 1930
    line [1902, 1903, 1904, 1905, 1906, 1905, 1908, 1910, 1912, 1918, 1916, 1917, 1918, 1919, 1921, 1922, 1924, 1926, 1928, 1928]
```

2026-11-24 1,902 → 2026-12-23 1,928（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e32a5f5b0ad5` · [字段定义](../../DATASET.md)*
