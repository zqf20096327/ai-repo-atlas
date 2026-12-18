# jjang-ai/mlxstudio

⭐ 1,010 · 推送 2026-12-17 · [GitHub](https://github.com/jjang-ai/mlxstudio) · [官网](https://mlx.studio) · 组织维护

**Apple Silicon 上运行本地 LLM 的 macOS 桌面应用与推理 API 服务**

为 vMLX 推理引擎提供原生 macOS 图形界面，可在 Apple Silicon Mac 上离线运行大语言模型、视觉语言模型、29+ 图像生成/编辑模型与本地视频生成模型。内置 OpenAI、Responses、Anthropic、Ollama 兼容 API 端点，可对接 Claude Code、Cursor、Cline 等客户端；提供 20 个内置 MCP 工具、前缀缓存控制、多 Mac 分布式推理、GGUF→MLX 转换与 JANG 量化。通过签名的 DMG 安装包分发，也可从源码构建；要求 macOS 14+ 与 Apple Silicon 芯片。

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

- 内置 OpenAI/Responses/Anthropic/Ollama 兼容 API 端点
- 20 个内置 MCP 工具（文件、shell、git、web 等）
- 支持文本、视觉、29+ 图像生成与本地视频生成模型
- 多 Mac 分布式推理与 Pure-SSD/线性 RAM+SSD 前缀缓存

## 适用场景

- 在 Mac 上离线运行本地大语言模型和视觉模型
- 把本地模型以 OpenAI/Anthropic 兼容 API 提供给 Claude Code、Cursor 等工具
- 在 Mac 上本地生成和编辑图片、生成视频
- 把多台 Apple Silicon Mac 组成分布式推理池

## 场景标签

`推理引擎` `图像生成` `视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3:  Native macOS app for the vMLX inference engine on Apple Silicon (M1–M5)
> L11: **MLX Studio** is the native macOS desktop app for vMLX — run frontier LLMs, vision-language models, 29+ image gene
> L51: - **Full API Parity** — OpenAI (`/v1/chat/completions`, `/v1/responses`, `/v1/images/*`, `/v1/videos/*`), Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "jjang-ai/mlxstudio 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 990 --> 1011
    line [991, 992, 993, 994, 996, 998, 1000, 1002, 1004, 1007, 1008, 1009, 1010]
```

2026-11-19 991 → 2026-12-18 1,010（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `0570f7fbe943` · [字段定义](../../DATASET.md)*
