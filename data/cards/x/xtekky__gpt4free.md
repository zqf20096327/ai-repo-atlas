# xtekky/gpt4free

⭐ 67,272 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/xtekky/gpt4free) · [官网](https://t.me/g4f_channel) · 组织维护

**聚合多提供商的 LLM 客户端/API，供开发者统一接入模型**

社区维护的多提供商聚合项目：提供 Python 客户端库、可选本地 Web GUI、基于 FastAPI 的 OpenAI 兼容推理 API、浏览器 JS 客户端与 Docker 镜像（full/slim）。附带 g4f CLI 的本地命令生成与多步 agent 模式（默认使用 GPT4All GGUF 本地模型栈，可选 Ollama/LlamaCpp 等提供商），并内置 MCP 服务器（stdio/HTTP 模式）供 Claude 等 AI 助手调用网页搜索、抓取与图像生成工具。部分提供商适配依赖 Chrome/Chromium 浏览器自动化。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,268 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)
- 安装:pypi 包 `g4f` 月下载 71,487
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP

## 能力要点

- OpenAI 兼容 REST API 与 Python/JS 客户端
- Docker full/slim 镜像及沙箱桌面镜像（TigerVNC+noVNC）
- g4f cmd/agent 本地命令生成与多步规划执行
- 内置 MCP 服务器（web_search/web_scrape/image_generation）

## 适用场景

- 通过统一 API 接入多个语言模型与媒体生成模型
- 本地部署 Web GUI 聊天界面
- 让 Claude 等 AI 助手通过 MCP 调用搜索与图像生成
- 用自然语言生成并执行本地 shell 命令

## 场景标签

`模型网关` `聊天机器人` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L17: GPT4Free (g4f) is a community-driven project that aggregates multiple accessible providers and interfaces to make w
> L27: - FastAPI-based OpenAI-compatible API (Inference API).
> L230: g4f cmd --provider Ollama "list the 5 largest files here"

## 星数曲线

```mermaid
xychart-beta
    title "xtekky/gpt4free 星数(近 26 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 67117 --> 67286
    line [67131, 67146, 67147, 67150, 67154, 67153, 67157, 67170, 67179, 67187, 67189, 67200, 67213, 67211, 67223, 67225, 67234, 67236, 67244, 67247, 67248, 67245, 67251, 67263, 67272, 67272]
```

2026-11-30 67,131 → 2026-12-29 67,272（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `58fcd605f6a7` · [字段定义](../../DATASET.md)*
