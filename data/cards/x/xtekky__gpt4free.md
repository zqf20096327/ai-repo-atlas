# xtekky/gpt4free

⭐ 67,288 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/xtekky/gpt4free) · [官网](https://t.me/g4f_channel) · 个人维护

**聚合多提供商接口的 LLM 接入客户端与 API 网关**

GPT4Free (g4f) 是社区维护的项目，聚合多个可访问的提供商适配器，提供 Python/JavaScript 客户端库、可选本地 Web GUI、FastAPI 实现的 OpenAI 兼容 REST API、CLI（含 g4f cmd/agent 本地命令执行代理）、MCP 服务器（web 搜索/抓取/图像生成工具），并支持图像/音频/视频生成与媒体持久化。安装方式为 PyPI、Docker（full/slim/沙箱桌面镜像）或源码。部分提供商适配器依赖 Chrome/Chromium 浏览器自动化。GPL v3 许可。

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

- OpenAI 兼容 REST API（FastAPI）与 Python/JS 客户端
- 多提供商适配器，含本地推理后端（Ollama/LlamaCpp/GPT4All GGUF）
- MCP 服务器提供 web_search、抓取与图像生成工具，可接入 Claude Desktop
- g4f cmd/agent CLI 支持自然语言生成并执行本地命令，多步计划逐步确认

## 适用场景

- 通过统一 API 与客户端接入多个 LLM 提供商
- 本地部署带 GUI 的聊天与媒体生成服务
- 为 Claude 等 AI 助手提供网页搜索与图像生成 MCP 工具
- 用自然语言命令行代理执行本地 shell 任务

## 场景标签

`模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L17: GPT4Free (g4f) is a community-driven project that aggregates multiple accessible providers and interfaces to make w
> L27: - FastAPI-based OpenAI-compatible API (Inference API).
> L30: - Multi-provider adapters (LLMs, media providers, local inference backends).

## 星数曲线

```mermaid
xychart-beta
    title "xtekky/gpt4free 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 67133 --> 67294
    line [67146, 67147, 67150, 67154, 67153, 67157, 67170, 67179, 67187, 67189, 67200, 67213, 67211, 67223, 67225, 67234, 67236, 67244, 67247, 67248, 67245, 67251, 67263, 67272, 67280, 67281, 67281]
```

2026-12-03 67,146 → 2027-01-02 67,281（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f430cfd647c9` · [字段定义](../../DATASET.md)*
