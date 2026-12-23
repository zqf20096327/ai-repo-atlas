# carlocontaldi/buia

⭐ 30 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/carlocontaldi/buia) · [官网](https://carlocontaldi.github.io/buia/) · 个人维护

**本地单人 AI 工作坊：自托管个人助手，生成文本/图像/视频**

以 llama.cpp（router 模式，CUDA）加 FastAPI agent 与 Web UI 组成的本地个人助手，通过 Docker Compose 编排多个服务：聊天模型一次加载一个到显存、SearXNG 搜索、可选 stable-diffusion.cpp 图像与 Wan 视频生成、可选 CogVideoX I2V。agent 具备文件工具读写笔记、网页抓取、以 BUIA.md 存储记忆、JSON 聊天历史与流式回复，可经 Tailscale 从手机访问。README 记录的开发测试环境为 RTX 5050（8 GB VRAM）/32 GB RAM 与 GTX 1650，其他硬件与模型未经作者测试。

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

- llama.cpp router 模式管理聊天模型，一次一个驻留显存
- 文本、图像与视频生成（stable-diffusion.cpp、Wan、CogVideoX）
- 文件工具读写笔记并以 BUIA.md 持久化记忆
- 一个 setup 脚本同时负责安装与更新，Web UI 从 Hugging Face 下载量化模型

## 适用场景

- 在本地 GPU 机器上运行不依赖云服务的个人 AI 助手
- 通过 Web UI 或手机生成图像与视频
- 让助手读写本地笔记文件并记住长期信息

## 场景标签

`AI 助手` `图像生成` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L9: A local standalone personal assistant: llama.cpp (router mode, CUDA) plus a small FastAPI agent and a web UI. It
> L10: generates text, images and videos, reads and writes your notes through file tools, searches the web and reads pages
> L16: |`llama`|always|llama.cpp server in router mode: the chat models, one in VRAM at a time|

## 星数曲线

```mermaid
xychart-beta
    title "carlocontaldi/buia 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1 --> 32
    line [3, 11, 16, 18, 20, 21, 25, 30, 30]
```

2026-12-14 3 → 2026-12-23 30（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `08947b0c6387` · [字段定义](../../DATASET.md)*
