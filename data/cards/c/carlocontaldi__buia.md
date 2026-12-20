# carlocontaldi/buia

⭐ 25 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/carlocontaldi/buia) · [官网](https://carlocontaldi.github.io/buia/) · 个人维护

**本地独立 AI 助手：文本/图像/视频生成、笔记与网络搜索**

BUIA 是本地运行的个人 AI 助手：以 llama.cpp（router 模式、CUDA）作为模型服务，配 FastAPI agent 与 Web UI，通过 Docker Compose 编排 llama、agent、searxng 等常驻服务，并可按标志启动 stable-diffusion.cpp（图像/Wan 视频）与 CogVideoX 视频生成。提供文件读写工具操作笔记、网络搜索与网页读取、BUIA.md 记忆、流式回复、JSON 聊天存档，可经 Tailscale 从手机访问。面向想在自己电脑上运行助手的用户，要求 NVIDIA GPU 与 Docker，开发测试基于 RTX 5050（8 GB VRAM）。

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

- llama.cpp router 模式聊天服务，一次一个模型驻留 VRAM
- 可选 stable-diffusion.cpp 图像与 Wan 视频生成、CogVideoX 2B 视频生成
- Web UI 含模型下载/选择（Hugging Face 仓库与量化）、图像与视频面板、聊天存档
- 单一 setup 脚本完成安装与更新，自检 Docker 与 GPU 访问

## 适用场景

- 在自己电脑上运行不依赖云端 API 的个人助手
- 本地生成图像与视频并浏览生成媒体库
- 用文件工具让助手读写我的笔记文件夹
- 通过 Tailscale 在手机上访问家中运行的助手

## 场景标签

`AI 助手` `图像生成` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L9: A local standalone personal assistant: llama.cpp (router mode, CUDA) plus a small FastAPI agent and a web UI. It
> L42: - Developed and measured on one machine: RTX 5050 Laptop GPU (8 GB VRAM), 32 GB RAM. The image and video presets as
> L145: The buia folder is the repository and the folder the agent reads and writes (`BUIA_PATH`). `setup.cmd` runs

## 星数曲线

```mermaid
xychart-beta
    title "carlocontaldi/buia 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1 --> 27
    line [3, 11, 16, 18, 20, 21, 25]
```

2026-12-14 3 → 2026-12-20 25（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `491a6339474e` · [字段定义](../../DATASET.md)*
