# carlocontaldi/buia

⭐ 35 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/carlocontaldi/buia) · [官网](https://carlocontaldi.github.io/buia/) · 个人维护

**本地单人 AI 工坊：llama.cpp+FastAPI 的个人助理，生成文本/图像/视频**

以 Docker Compose 编排的本地个人助理：llama.cpp 服务器（router 模式、CUDA，同一时间一个聊天模型驻留 VRAM）负责文本，FastAPI agent 与 Web UI 暴露在 127.0.0.1:8000（唯一发布端口），SearXNG 做网页搜索后端；可选启动 stable-diffusion.cpp（图像与 Wan 视频）和 CogVideoX 2B/5B（I2V）。Agent 通过文件工具读写笔记，记忆存于 BUIA.md 与 memory/，聊天记录为 JSON 文件，支持流式回复、多模态输入，可经 Tailscale 从手机访问。在 RTX 5050（8GB VRAM）/GTX 1650 两台机器上测试过。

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

- llama.cpp router 模式管理多个 GGUF 聊天模型，一次一个驻留 VRAM
- 文本、图像（stable-diffusion.cpp）、视频（Wan / CogVideoX）三类生成
- 文件工具读写笔记，BUIA.md 与 memory/ 作持久记忆，Web UI 可下载 Hugging Face 量化模型
- 唯一发布端口为 Web UI，可经 Tailscale 从手机访问

## 适用场景

- 在本地 GPU 机器上自建文本/图像/视频生成的个人助理
- 通过 Web UI 管理与切换本地 Hugging Face 量化模型
- 让助手读写本地笔记文件夹并联网搜索资料
- 在手机上通过 Tailscale 访问家庭服务器上的助手

## 场景标签

`AI 助手` `图像生成` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L9: A local standalone personal assistant: llama.cpp (router mode, CUDA) plus a small FastAPI agent and a web UI. It
> L10: generates text, images and videos, reads and writes your notes through file tools, searches the web and reads pages
> L19: |`sd`, `sd-video`|`-Sd` / `--sd`|stable-diffusion.cpp: image generation and video generation (Wan)|

## 星数曲线

```mermaid
xychart-beta
    title "carlocontaldi/buia 星数(近 13 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 38
    line [3, 11, 16, 18, 20, 21, 25, 30, 31, 30, 32, 35, 35]
```

2026-12-14 3 → 2027-01-02 35（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3f1096840c91` · [字段定义](../../DATASET.md)*
