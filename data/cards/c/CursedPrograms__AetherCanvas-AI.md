# CursedPrograms/AetherCanvas-AI

⭐ 25 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/CursedPrograms/AetherCanvas-AI) · [官网](https://cursedprograms.github.io/AetherCanvas-AI/) · 个人维护

**本地 GPU 视觉生成 Web 应用：文生图、改图、修补、扩图与视频**

基于 Flask 的本地 Web 应用，提供浏览器 UI 与 JSON API，自身不跑模型，而是通过 HTTP 驱动 ComfyUI 后端执行 GGUF 工作流，覆盖文生图、指令改图、遮罩修补、扩图、姿态控制、放大、背景替换、重打光、视频生成与补帧。可选接入本地 Ollama 做提示词改写。要求 NVIDIA GPU（6 GB VRAM 起测）、32 GB 内存以上，并需单独安装 ComfyUI 与 leejet 版 ComfyUI-GGUF 节点、下载模型权重并校验 SHA-256。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Web UI 驱动 ComfyUI 工作流：文生图、改图、修补、扩图、重打光、视频
- 模型页可在应用内查看/续传下载缺失或可选模型
- 任务队列带进度条、取消与服务器端任务保留
- 可选本地 Ollama LLM 改写短提示为详细提示

## 适用场景

- 在自己的 GPU 上本地生成图片与短视频
- 对照片做指令式编辑、局部重绘与扩图
- 给照片换背景、抠主体或改变光照
- 用单张照片生成保持人脸的视频

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L13: **One local web app for visual AI.** A **Flask server** — web UI and JSON API — for text-to-image
> L78: itself — it drives a **ComfyUI** backend over HTTP, patching the API-format workflow in this repo
> L125: - **GPU:** NVIDIA with 6 GB VRAM or more (tested on an RTX 2060 6 GB).

## 星数曲线

```mermaid
xychart-beta
    title "CursedPrograms/AetherCanvas-AI 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06"]
    y-axis "stars" 12 --> 26
    line [13, 24, 25, 25]
```

2026-11-29 13 → 2026-12-06 25（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a2d3290132d7` · [字段定义](../../DATASET.md)*
