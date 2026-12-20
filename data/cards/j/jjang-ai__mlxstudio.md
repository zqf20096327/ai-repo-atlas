# jjang-ai/mlxstudio

⭐ 1,009 · 推送 2026-12-19 · [GitHub](https://github.com/jjang-ai/mlxstudio) · [官网](https://mlx.studio) · 组织维护

**Mac 上运行本地 LLM 的原生桌面客户端与推理引擎封装**

面向 Apple Silicon Mac 的原生 macOS 桌面应用，为 vMLX 推理引擎提供图形界面，支持本地离线运行 LLM、视觉语言模型、29+ 图像生成模型与本地视频生成，并内置 OpenAI/Responses/Anthropic/Ollama 兼容 API 端点供外部工具接入。功能包括 20 个 MCP 内置工具、前缀缓存控制、GGUF 转 MLX 与量化、多 Mac 分布式推理。通过 DMG 安装包分发，源码在另一仓库维护；运行需 macOS 14+ 与 Apple Silicon 芯片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 OpenAI、Anthropic、Ollama 兼容 API 端点
- 20 个内置 MCP 工具（文件、shell、git、web 搜索等）
- Pure-SSD 与 RAM+SSD 前缀缓存控制
- 跨 Thunderbolt 5/以太网/WiFi/Tailscale 的多 Mac 分布式推理

## 适用场景

- 在 Mac 上本地离线运行大模型聊天与推理
- 为 Claude Code、Cursor 等工具提供本地 API 后端
- 本地生成图像和视频
- 将多台 Apple Silicon Mac 组成推理池

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3:  Native macOS app for the vMLX inference engine on Apple Silicon (M1–M5)
> L11: **MLX Studio** is the native macOS desktop app for vMLX — run frontier LLMs, vision-language models, 29+ image gene
> L63: - **Full API Parity** — OpenAI (`/v1/chat/completions`, `/v1/responses`, `/v1/images/*`, `/v1/videos/*`), Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "jjang-ai/mlxstudio 星数(近 15 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 990 --> 1011
    line [991, 992, 993, 994, 996, 998, 1000, 1002, 1004, 1007, 1008, 1009, 1010, 1009, 1009]
```

2026-11-21 991 → 2026-12-20 1,009（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7be7c7f9474e` · [字段定义](../../DATASET.md)*
