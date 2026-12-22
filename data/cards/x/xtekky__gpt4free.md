# xtekky/gpt4free

⭐ 67,244 · Python · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/xtekky/gpt4free) · [官网](https://t.me/g4f_channel) · 组织维护

**聚合多个可用 provider 的 LLM 接入库，提供 GUI 与兼容 OpenAI 的 API**

社区驱动的多 provider 聚合项目：将多个可访问的 LLM 与媒体生成 provider 封装为统一入口，提供 Python 同步/异步客户端、JavaScript 客户端、本地 Web GUI、FastAPI 实现的 OpenAI 兼容 REST API，以及 CLI（含自然语言生成 shell 命令的 g4f cmd）和 MCP 服务器（web_search/web_scrape/image_generation 工具，可接入 Claude Desktop）。安装支持 PyPI、Docker（full/slim）与源码；部分 provider 需 Chrome/Chromium 浏览器自动化；另有 Rust 重写版（server/CLI/桌面应用）与沙箱桌面镜像。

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

- 聚合多 provider 适配器（LLM、媒体生成、本地推理后端）
- 提供 OpenAI 兼容的 FastAPI 推理接口与本地 Web GUI
- 内置 MCP 服务器，支持 stdio 与 HTTP 两种模式
- 支持 PyPI、Docker full/slim 镜像与源码三种安装方式

## 适用场景

- 用统一客户端代码调用多个 LLM provider
- 本地部署带 GUI 的推理 API 服务
- 把网页搜索、抓取与图像生成接入 Claude 等 AI 助手
- 无 API key 环境下通过可用 provider 生成文本与媒体

## 场景标签

`聊天机器人` `图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: GPT4Free (g4f) is a community-driven project that aggregates multiple accessible providers and interfaces to make w
> L33: - FastAPI-based OpenAI-compatible API (Inference API).
> L36: - Multi-provider adapters (LLMs, media providers, local inference backends).

## 星数曲线

```mermaid
xychart-beta
    title "xtekky/gpt4free 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 67083 --> 67258
    line [67100, 67097, 67110, 67114, 67119, 67127, 67131, 67146, 67147, 67150, 67154, 67153, 67157, 67170, 67179, 67187, 67189, 67200, 67213, 67211, 67223, 67225, 67234, 67236, 67244]
```

2026-11-23 67,100 → 2026-12-22 67,244（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `818b75a87050` · [字段定义](../../DATASET.md)*
