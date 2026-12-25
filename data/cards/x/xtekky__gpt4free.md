# xtekky/gpt4free

⭐ 67,245 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/xtekky/gpt4free) · [官网](https://t.me/g4f_channel) · 组织维护

**聚合多 Provider 免费接入 LLM 的客户端与 API 服务**

社区驱动的多 Provider 聚合项目：将多个可访问的 LLM 与媒体生成 Provider 收拢为统一入口，提供 Python/JavaScript 客户端库、OpenAI 兼容的 FastAPI 推理 API、可选本地 Web GUI、CLI（含本地模型驱动的命令生成）与 MCP Server（web_search/web_scrape/image_generation 工具，可接入 Claude Desktop）。安装走 PyPI、Docker（full/slim/sandbox-desktop 镜像）或源码；部分 Provider 需 Chrome/Chromium 浏览器自动化并登录获取 cookies/HAR。另含 Rust 重写版（server/CLI/桌面应用）。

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

- OpenAI 兼容 REST 推理 API 与 Python/JS 客户端库
- MCP Server 提供联网搜索、网页抓取与图像生成工具
- Docker 沙箱桌面镜像内置 100+ AI 工具并带出站防火墙
- g4f cmd 支持本地模型（GPT4All GGUF/Ollama/LlamaCpp）生成并执行命令

## 适用场景

- 用一个 OpenAI 兼容 API 接入多个模型 Provider
- 给 Claude 等 AI 助手挂载搜索/抓取/图像生成工具
- 本地起一个带 Web GUI 的聊天与媒体生成服务

## 场景标签

`聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: GPT4Free (g4f) is a community-driven project that aggregates multiple accessible providers and interfaces to make w
> L33: - FastAPI-based OpenAI-compatible API (Inference API).
> L246: ### MCP Server

## 星数曲线

```mermaid
xychart-beta
    title "xtekky/gpt4free 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 67097 --> 67261
    line [67110, 67114, 67119, 67127, 67131, 67146, 67147, 67150, 67154, 67153, 67157, 67170, 67179, 67187, 67189, 67200, 67213, 67211, 67223, 67225, 67234, 67236, 67244, 67247, 67248, 67245]
```

2026-11-26 67,110 → 2026-12-25 67,245（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `93fc51cfe77a` · [字段定义](../../DATASET.md)*
