# CubicLM/CubicLM

⭐ 23 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/CubicLM/CubicLM) · [官网](https://cubiclm.vercel.app) · 个人维护

**安卓/Windows 端本地+云多模型 AI 聊天客户端，含 OpenAI 兼容服务器**

单一 Flutter 代码库打包为 Android 原生应用与 Windows 桌面应用的 AI 聊天客户端：本地侧通过 llama.cpp（GGUF，Vulkan/OpenCL GPU 加速）与 Google LiteRT-LM 在设备上运行 18+ 个模型，支持 Stable Diffusion 1.5 端侧生图与 Qwen2-VL 等视觉模型；云侧内置 25 个 OpenAI 兼容提供商，并内嵌 8080 端口的 OpenAI 兼容 API 服务器。功能含 Skills/MCP 扩展、聊天上下文记忆、多模型互评投票（Best Artificial Output）、15 种语言界面。离线使用无需 API key；默认无遥测。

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

- 本地推理引擎 llama.cpp（GPU 加速）与 LiteRT-LM，支持 GPU 失败自动回退 CPU
- 内置 25 个云端提供商接入与 OpenAI 兼容 API 服务器（端口 8080）
- 端侧 Stable Diffusion 1.5 图像生成与 Qwen2-VL 视觉模型
- 按检测到的 RAM/SoC 自动配置上下文大小与量化建议（RAM Guard）

## 适用场景

- 在 Android 手机上离线运行本地 LLM 聊天
- 统一界面切换多家云端模型 API
- 把手机变成局域网内的 OpenAI 兼容端点供 homelab 调用
- 在设备上直接生成图像与理解图片

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L49: > 📱⚡ A cross-platform AI chat application with local on-device inference and multi-provider cloud AI support. Runs 
> L65: - ☁️ **25 built-in cloud providers** — swap between OpenAI, Anthropic, Gemini, Groq, or any OpenAI-compatible endpo
> L242: - **LLM inference** via llama.cpp with **GGUF** models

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `36c7ff021d02` · [字段定义](../../DATASET.md)*
