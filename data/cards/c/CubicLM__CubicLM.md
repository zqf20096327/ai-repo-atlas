# CubicLM/CubicLM

⭐ 22 · C++ · MIT · 推送 2026-12-20 · [GitHub](https://github.com/CubicLM/CubicLM) · [官网](https://cubiclm.vercel.app) · 个人维护

**本地 GPU 推理+多云接入的跨平台 AI 聊天应用**

基于 Flutter 单一代码库的跨平台 AI 聊天应用，提供 Android（arm64/armv7/x86_64 APK）与 Windows x64 构建。核心机制：通过 llama.cpp（GGUF，Vulkan/OpenCL GPU 加速）与 Google LiteRT-LM 在 Android 设备本地推理，支持 24 家云服务商接入与 OpenAI 兼容端点；内置端口 8080 的 OpenAI 兼容 API 服务器、设备端 Stable Diffusion 1.5 图像生成、视觉模型、Skills/MCP 扩展、15 种语言界面。默认无遥测，支持完全离线聊天。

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

- llama.cpp（Vulkan/OpenCL）与 LiteRT-LM 双引擎本地推理，含 GPU 崩溃自动回退
- 接入 24 家云服务商，任意 OpenAI 兼容端点可配
- 内置 OpenAI 兼容 API 服务器，手机可作本地端点（8080 端口）
- 设备端 Stable Diffusion 1.5 图像生成与 SoC/RAM 自适应参数配置

## 适用场景

- 在 Android 手机上离线运行 GGUF/LiteRT-LM 模型聊天
- 一个客户端切换多家云模型服务商
- 把手机作为家庭实验室的 OpenAI 兼容推理端点
- 在设备端生成 Stable Diffusion 图像

## 场景标签

`聊天机器人` `推理引擎` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L49: > 📱⚡ A cross-platform AI chat application with local on-device inference and multi-provider cloud AI support. Runs 
> L233: - **LLM inference** via llama.cpp with **GGUF** models
> L65: - ☁️ **24 cloud providers** — swap between OpenAI, Anthropic, Gemini, Groq, or any OpenAI-compatible endpoint

## 星数曲线

```mermaid
xychart-beta
    title "CubicLM/CubicLM 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-18", "2026-12-21"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-22 21 → 2026-12-21 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9805f1348dfb` · [字段定义](../../DATASET.md)*
