# carlocontaldi/buia

⭐ 30 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/carlocontaldi/buia) · [官网](https://carlocontaldi.github.io/buia/) · 个人维护

**本地个人 AI 助手：llama.cpp+FastAPI 生成文本图像视频并读写笔记**

以 Docker Compose 编排的本地独立个人助理：llama.cpp server 以 router 模式常驻（一次一个模型在 VRAM），FastAPI agent 与 Web UI 提供聊天、文件工具读写笔记（BUIA.md 与 memory/）、经 SearXNG 的网页搜索与页面读取、JSON 聊天历史与流式回复，可通过 Tailscale 从手机访问。可选启用 stable-diffusion.cpp 的图像/视频生成与 CogVideoX 的 I2V 视频生成。仅支持 NVIDIA GPU（Windows 11+Docker Desktop 或 Linux+Docker Engine），作者注明仅在两台机器上测试过。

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

- llama.cpp router 模式承载聊天模型，经 Web UI 下载 Hugging Face 量化模型并标记 fits
- stable-diffusion.cpp 图像/视频（Wan）与 CogVideoX 2B/5B I2V 可选生成服务
- 文件工具读写本地笔记，BUIA.md 作为记忆，SearXNG 提供网页搜索
- 单一 setup 脚本同时负责安装与更新，检查 Docker 与 GPU 访问

## 适用场景

- 在本地 GPU 上运行不依赖云服务的个人聊天助手
- 用文本生成图像和视频并保存到图库
- 让助手读取、写入和整理本地笔记文件
- 通过 Tailscale 在手机上访问家中运行的助手

## 场景标签

`AI 助手` `图像生成` `视频生成` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L9: A local standalone personal assistant: llama.cpp (router mode, CUDA) plus a small FastAPI agent and a web UI. It
> L10: generates text, images and videos, reads and writes your notes through file tools, searches the web and reads pages
> L19: |`sd`, `sd-video`|`-Sd` / `--sd`|stable-diffusion.cpp: image generation and video generation (Wan)|

## 星数曲线

```mermaid
xychart-beta
    title "carlocontaldi/buia 星数(近 11 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1 --> 33
    line [3, 11, 16, 18, 20, 21, 25, 30, 31, 30, 30]
```

2026-12-14 3 → 2026-12-26 30（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `311539062fe0` · [字段定义](../../DATASET.md)*
