# CubicLM/CubicLM

⭐ 23 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/CubicLM/CubicLM) · [官网](https://cubiclm.vercel.app) · 个人维护

**跨平台 AI 聊天应用：Android/Windows 本地与云端推理**

基于 Flutter 单代码库的跨平台 AI 聊天应用，发布为 Android 原生应用与 Windows 桌面应用。本地通过 GPU 加速的 llama.cpp 与 Google LiteRT-LM 运行 18+ 款模型，支持设备端 Stable Diffusion 1.5 图像生成与视觉模型；同时可接入 24 家云服务商或任意 OpenAI 兼容端点。内置本地记忆、Skills/MCP 扩展、端口 8080 的 OpenAI 兼容 API 服务器，以及 15 种语言界面。Windows 本地能力部分依赖捆绑的 llama-server sidecar，LiteRT 与图像生成仅 Android 端可用，Web 版尚未发布。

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

- 本地推理：llama.cpp（Vulkan/OpenCL GPU 加速）与 LiteRT-LM（NPU 优化）
- 设备端 Stable Diffusion 1.5 图像生成（safetensors，isolate 处理）
- 接入 24 家云服务商及任意 OpenAI 兼容端点，内置端口 8080 的 API 服务器
- RAM Guard 与设备 RAM 分级自动配置上下文大小

## 适用场景

- 在 Android 手机上离线运行 GGUF/LiteRT 模型聊天
- 将手机变为局域网内的 OpenAI 兼容 API 端点
- 多模型多轮辩论投票生成共识回答
- 通过 MCP 与 Skills 扩展实时工具调用

## 场景标签

`聊天机器人` `AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L49: > 📱⚡ A cross-platform AI chat application with local on-device inference and multi-provider cloud AI support. Runs 
> L57: **CubicLM** is a *single Flutter codebase* that ships as a **native Android app**, a **Windows desktop app**, and (
> L63: - 🔒 **Full offline capability** — download a model once, chat forever without internet

## 星数曲线

```mermaid
xychart-beta
    title "CubicLM/CubicLM 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-25 21 → 2026-12-24 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `21022728cad5` · [字段定义](../../DATASET.md)*
