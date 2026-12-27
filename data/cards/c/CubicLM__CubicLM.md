# CubicLM/CubicLM

⭐ 23 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/CubicLM/CubicLM) · [官网](https://cubiclm.vercel.app) · 个人维护

**跨平台 AI 聊天应用：手机本地跑 LLM 并接入 25 家云端**

基于单一 Flutter 代码库的跨平台 AI 聊天应用，当前提供 Android APK 与 Windows x64 安装包。通过 GPU 加速的 llama.cpp 与 Google LiteRT-LM 在设备上运行 GGUF/.litertlm 模型，支持 Vulkan/OpenCL/NPU 后端；可连接 25 个内置云端 provider 或任意 OpenAI 兼容端点；内置本地内存、Skills/MCP 扩展，以及可把设备变为 OpenAI 兼容端点的本地 API 服务器（端口 8080）。离线可用、默认无遥测；Web 版因 dart:ffi 限制尚未发布，iOS 未随附。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp（Vulkan/OpenCL GPU 加速）与 LiteRT-LM（NPU 优化）双本地推理引擎
- 25 个内置云端 provider，支持任意 OpenAI 兼容端点
- 设备端 Stable Diffusion 1.5 图像生成与 Qwen2-VL 等视觉模型
- 内置 OpenAI 兼容 API 服务器与 Skills/MCP 扩展机制

## 适用场景

- 在 Android 手机上离线运行本地大模型聊天
- 在同一个客户端里切换使用多家云端模型 API
- 把手机/电脑作为 OpenAI 兼容端点接入家庭实验室其他应用
- 低网络环境下进行设备端图像生成

## 场景标签

`聊天机器人` `AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L49: > 📱⚡ A cross-platform AI chat application with local on-device inference and multi-provider cloud AI support. Runs 
> L63: - 🔒 **Full offline capability** — download a model once, chat forever without internet
> L244: - **LLM inference** via llama.cpp with **GGUF** models

## 星数曲线

```mermaid
xychart-beta
    title "CubicLM/CubicLM 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-18", "2026-12-22", "2026-12-27"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-28 21 → 2026-12-27 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3edad1b02014` · [字段定义](../../DATASET.md)*
