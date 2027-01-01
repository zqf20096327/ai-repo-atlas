# CubicLM/CubicLM

⭐ 24 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/CubicLM/CubicLM) · [官网](https://cubiclm.vercel.app) · 个人维护

**跨平台 AI 聊天应用：手机/PC 本地跑 LLM 并接入 25 家云服务**

基于 Flutter 单一代码库的 AI 聊天应用，发布为 Android 与 Windows 安装包（Web 版未发布）。通过 GPU 加速的 llama.cpp（GGUF）与 Google LiteRT-LM 在设备端运行 18+ 预置模型，支持 SD1.5 本地图像生成、视觉模型，可接入 25 个内置云服务商，并内嵌 OpenAI 兼容 API 服务器（端口 8080）。提供 Skills/MCP 扩展、15 种语言界面、RAM 保护与按设备自动调参；Android 支持完整离线运行，Windows 部分能力（LiteRT/SD）仅 Android 可用。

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

- 本地推理双引擎：llama.cpp（Vulkan/OpenCL）与 LiteRT-LM（NPU 优化）
- 25 个内置云服务商接入，含 OpenAI 兼容端点
- 内置 OpenAI 兼容 API 服务器，可将设备作为端点
- SD1.5 设备端图像生成与 Qwen2-VL 等视觉模型

## 适用场景

- 在 Android 手机上离线运行 GGUF/LiteRT 模型对话
- 用单一客户端切换多家云模型服务商
- 把手机变成局域网内的 OpenAI 兼容端点

## 场景标签

`聊天机器人` `图像生成` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L49: > 📱⚡ A cross-platform AI chat application with local on-device inference and multi-provider cloud AI support. Runs 
> L63: - 🔒 **Full offline capability** — download a model once, chat forever without internet
> L66: - 🏆 **Best Artificial Output** — 2–4 cloud models read, critique, debate & vote on each other's answers to produce 

## 星数曲线

```mermaid
xychart-beta
    title "CubicLM/CubicLM 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-22", "2026-12-28", "2027-01-01"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-12-03 21 → 2027-01-01 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9fe334ae406d` · [字段定义](../../DATASET.md)*
