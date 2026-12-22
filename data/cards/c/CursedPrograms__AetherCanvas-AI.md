# CursedPrograms/AetherCanvas-AI

⭐ 26 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/CursedPrograms/AetherCanvas-AI) · [官网](https://cursedprograms.github.io/AetherCanvas-AI/) · 个人维护

**本地 GPU 视觉 AI Web 应用：文生图、修图、重绘、扩图与视频**

基于 Flask 的本地 Web 应用，提供浏览器 UI 与 JSON API，驱动 ComfyUI 后端执行 Qwen-Image 2.1 GGUF 等模型。功能涵盖文生图（含可选 Krea 2 Turbo、SDXL、Chroma1-HD）、指令式照片编辑、蒙版 inpainting、扩图、姿态控制、放大、背景抠图、重打光、视频插帧与文生视频。需 6 GB 以上显存 GPU 与预装 ComfyUI；提供模型下载管理页、任务队列与可选 Ollama 提示词增强。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Flask UI/API 驱动 ComfyUI 工作流，模型以 GGUF 格式运行在本机 GPU
- 覆盖生成、编辑、inpaint、uncrop、pose、upscale、抠背景、relight、视频 FX 与视频生成
- Models 页面查看/续传下载缺失或可选模型
- 任务队列带进度条、取消与服务端任务持久化

## 适用场景

- 在自己 GPU 上本地生图而不依赖云端服务
- 对照片做指令式编辑、局部重绘或扩图
- 用一张照片生成 2–5 秒短视频或做视频插帧

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L13: **One local web app for visual AI.** A **Flask server** — web UI and JSON API — for text-to-image
> L77: The Flask app in `app.py` serves a browser UI and a small JSON API. It does not run the model
> L78: itself — it drives a **ComfyUI** backend over HTTP, patching the API-format workflow in this repo

## 星数曲线

```mermaid
xychart-beta
    title "CursedPrograms/AetherCanvas-AI 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-21", "2026-12-22"]
    y-axis "stars" 12 --> 27
    line [13, 24, 25, 26, 26]
```

2026-11-29 13 → 2026-12-22 26（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `729380031619` · [字段定义](../../DATASET.md)*
