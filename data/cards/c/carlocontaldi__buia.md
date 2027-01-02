# carlocontaldi/buia

⭐ 37 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/carlocontaldi/buia) · [官网](https://carlocontaldi.github.io/buia/) · 个人维护

**自有 NVIDIA GPU 上运行的本地个人 AI 助手**

BUIA 是本地独立运行的个人助手：以 llama.cpp（router 模式、CUDA）为核心，配合 FastAPI agent 与 Web UI，在自有 NVIDIA GPU 上生成文本、图像与视频，通过文件工具读写笔记，经 SearXNG 搜索网页并读取页面，在 BUIA.md 中记录记忆，聊天历史存为 JSON 文件，可经 Tailscale 从手机访问。MIT 许可，无账号、API key 或订阅；定位是私有文件与客户工作留在本机。要求 NVIDIA GPU、Docker 与较新驱动；AMD/Intel/Apple GPU 不支持。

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

- llama.cpp 路由模式下聊天模型一次加载一个到显存，配合 FastAPI agent 与 Web UI
- stable-diffusion.cpp 与 CogVideoX（Diffusers/PyTorch）提供图像与视频生成
- 文件工具读写笔记、SearXNG 网页搜索、BUIA.md 记忆、流式回复与 JSON 聊天历史
- MIT 许可，无账号、API key、订阅或按 token 计费

## 适用场景

- 在自有 GPU 上私密地使用聊天、图像与视频生成
- 处理含客户隐私内容的工作而不上传到外部服务器
- 从手机通过 Tailscale 访问本机助手

## 场景标签

`AI 助手` `图像生成` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L15: BUIA is a local standalone personal assistant: llama.cpp (router mode, CUDA) plus a small FastAPI agent and a web U
> L16: generates text, images and videos, reads and writes your notes through file tools, searches the web and reads pages
> L29: - **No meter.** MIT-licensed, with no account, API key, subscription or per-token price. You supply the hardware an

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `fe5119669a63` · [字段定义](../../DATASET.md)*
