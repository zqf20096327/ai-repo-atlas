# pandyzhou/perch

⭐ 6 · JavaScript · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/pandyzhou/perch) · [官网](https://pandyzhou.github.io/perch/) · 个人维护 · 中文 README

**给小团队共用 Colab GPU 的自部署面板：抢机保活并部署生图与对话模型**

自部署的 Web 面板，通过 Google 官方 Colab CLI 按优先级抢占 T4/L4/G4/H100/A100、TPU 等机型并自动保活，支持多 Google 账号同时抢机。机器上以插件形式部署 ComfyUI 生图（MOSS-Image）、Basalt（Qwen4）与 llama.cpp 对话模型；面板提供 OpenAI/Anthropic 兼容的 /v1 对话接口、MCP 服务、素材库与机器监控。Docker 镜像发布于 GHCR（仅 amd64），也可源码构建（Rust+React）。README 提示自动抢机可能违反 Colab 条款，需自担风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过官方 Colab CLI 抢机、保活、会话丢失自动重抢，支持多账号多机器
- 插件机制部署 ComfyUI 生图与 llama.cpp（GGUF）对话模型，插件可自写
- 提供 OpenAI 与 Anthropic 格式的 /v1 对话接口及默认启用的 MCP 服务
- 生成文件存入面板素材库，机器释放后仍保留

## 适用场景

- 几个人共用 Colab 账号时统一抢机、保活和管理 GPU 机器
- 在免费/低价 Colab 机器上部署 ComfyUI 做文生图和改图
- 用 llama.cpp 在抢到的机器上跑自己的 GGUF 模型并接客户端对话
- 让 Claude Code、Cursor 等 AI 客户端通过 MCP 操作面板

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L4:  Perch 是一个自己部署的 Web 面板，给几个人共用 Colab 账号和机器：它通过 Google 官方的 Colab CLI 抢占 GPU / TPU 机器并保活，再用插件在机器上部署 ComfyUI（MOSS 生图）、Ba
> L84: - **OpenAI / Anthropic 兼容接口**：同时提供 OpenAI 和 Anthropic 格式的对话接口，可以接 Cherry Studio、Claude Code、Codex 等客户端。
> L103: - **对话接口 `/v1`**：把运行中的对话插件同时作为 OpenAI Chat Completions（`/v1/chat/completions`）、OpenAI Responses（`/v1/responses`）和 

## 星数曲线

```mermaid
xychart-beta
    title "pandyzhou/perch 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 5 --> 8
    line [6, 7, 6, 6]
```

2026-12-18 6 → 2026-12-24 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `f519ef04d6a0` · [字段定义](../../DATASET.md)*
