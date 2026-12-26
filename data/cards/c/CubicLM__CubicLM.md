# CubicLM/CubicLM

⭐ 23 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/CubicLM/CubicLM) · [官网](https://cubiclm.vercel.app) · 个人维护

**跨平台 AI 聊天客户端：本地 GPU 推理 + 25 个云服务商接入**

基于单一 Flutter 代码库构建的 AI 聊天应用，发布为 Android 原生应用与 Windows 桌面应用（Web 版规划中）。本地侧通过 llama.cpp（GGUF，Vulkan/OpenCL）与 Google LiteRT-LM 在设备上运行 18+ 模型，支持 Stable Diffusion 1.5 本地图像生成与视觉模型；云侧内置 25 个服务商及任意 OpenAI 兼容端点，并提供本地 OpenAI 兼容 API 服务器（端口 8080）。扩展机制包括 Skills 与 MCP，支持 15 种语言界面。Windows 版引擎能力受限：LiteRT-LM 与本地图像生成仅 Android 优先。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Android 上经 llama.cpp（Vulkan/OpenCL）与 LiteRT-LM 实现本地 GPU 推理
- 25 个内置云服务商及任意 OpenAI 兼容端点接入
- 内置 OpenAI 兼容 API 服务器（端口 8080）与 Skills/MCP 扩展
- 设备自动配置：按 RAM 分层调整上下文与 max tokens，含 RAM Guard

## 适用场景

- 在 Android 手机上离线运行 GGUF/LiteRT 模型聊天
- 一个客户端切换多家云模型与 OpenAI 兼容端点
- 把手机作为 OpenAI 兼容端点供局域网内其他程序调用
- 在设备端生成 Stable Diffusion 1.5 图像

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L49: > 📱⚡ A cross-platform AI chat application with local on-device inference and multi-provider cloud AI support. Runs 
> L63: - 🔒 **Full offline capability** — download a model once, chat forever without internet
> L241: ### 🦙 llama.cpp Engine

## 星数曲线

```mermaid
xychart-beta
    title "CubicLM/CubicLM 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-27 21 → 2026-12-26 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ae9cc42b7885` · [字段定义](../../DATASET.md)*
