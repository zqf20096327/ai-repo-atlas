# carlocontaldi/buia

⭐ 30 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/carlocontaldi/buia) · [官网](https://carlocontaldi.github.io/buia/) · 个人维护

**本地单机个人 AI 助手：文本/图像/视频生成加笔记工具**

以 llama.cpp（router 模式、CUDA）为后端，配 FastAPI agent 与 Web UI 的本地个人助手：生成文本、图像（stable-diffusion.cpp）和视频（Wan、CogVideoX），通过文件工具读写笔记，用 SearXNG 搜索网页并读取页面，在 BUIA.md 中记忆信息，流式回复，聊天记录存为 JSON 文件，可经 Tailscale 从手机访问。仅发布 127.0.0.1:8000 一个端口。仅支持 NVIDIA GPU 的 Windows 11（WSL2+Docker Desktop）或 Linux（Docker Engine），仅在一台 RTX 5050（8 GB VRAM）机器上开发测试，其他硬件未经测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp 路由模式服务聊天模型，一次一个模型在 VRAM
- stable-diffusion.cpp 图像生成与 Wan/CogVideoX 视频生成，按需启用
- 文件工具读写笔记与记忆文件 BUIA.md，SearXNG 提供网页搜索
- Web UI 管理模型下载（Hugging Face repo/quant），聊天记录与生成媒体存本地

## 适用场景

- 在本地 GPU 机器上搭建不依赖云服务的个人 AI 助手
- 从手机经 Tailscale 访问家里的助手生成文本、图像或视频
- 让助手读写本地笔记并联网搜索补充信息

## 场景标签

`AI 助手` `图像生成` `视频生成` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L9: A local standalone personal assistant: llama.cpp (router mode, CUDA) plus a small FastAPI agent and a web UI. It
> L10: generates text, images and videos, reads and writes your notes through file tools, searches the web and reads pages
> L42: - Developed and measured on one machine: RTX 5050 Laptop GPU (8 GB VRAM), 32 GB RAM. The image and video presets as

## 星数曲线

```mermaid
xychart-beta
    title "carlocontaldi/buia 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1 --> 33
    line [3, 11, 16, 18, 20, 21, 25, 30, 31, 30]
```

2026-12-14 3 → 2026-12-25 30（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `76cb2f541a5b` · [字段定义](../../DATASET.md)*
