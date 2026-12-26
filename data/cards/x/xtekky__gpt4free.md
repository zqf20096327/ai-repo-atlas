# xtekky/gpt4free

⭐ 67,251 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/xtekky/gpt4free) · [官网](https://t.me/g4f_channel) · 组织维护

**为开发者聚合多提供商 LLM 接入的客户端与 OpenAI 兼容 API**

GPT4Free (g4f) 是社区驱动的项目，聚合多个可访问的提供商与接口，提供多提供商适配器、本地 Web GUI、FastAPI 实现的 OpenAI 兼容推理 API、Python/JavaScript 客户端库，以及图像/音频/视频生成工具。安装方式包括 Docker（full/slim 镜像）、pip（含可选 extras 分组）与源码；部分提供商适配器需要 Chrome/Chromium 浏览器自动化。另含 CLI 命令助手（默认使用 GPT4All GGUF 本地模型栈）、MCP 服务器（stdio/HTTP 模式，提供 web_search、web_scrape、image_generation 等工具）与沙箱桌面镜像。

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

- 多提供商适配器 + OpenAI 兼容 FastAPI 推理 API
- Python/JS 客户端、本地 Web GUI、full/slim Docker 镜像
- 内置 MCP 服务器（stdio/HTTP），供 Claude 等助手调用搜索/抓取/图像生成
- CLI 命令助手默认使用本地 GPT4All GGUF 模型栈（Llama 3.2 3B）

## 适用场景

- 在本地搭建 OpenAI 兼容 API 供自有程序调用多提供商模型
- 用本地 GUI 或客户端库直接发起文本与图像生成
- 通过 MCP 服务器给桌面 AI 助手接入网页搜索与抓取能力
- 在沙箱桌面环境中运行 100+ 预装 AI 工具

## 场景标签

`聊天机器人` `模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L17: GPT4Free (g4f) is a community-driven project that aggregates multiple accessible providers and interfaces to make w
> L27: - FastAPI-based OpenAI-compatible API (Inference API).
> L30: - Multi-provider adapters (LLMs, media providers, local inference backends).

## 星数曲线

```mermaid
xychart-beta
    title "xtekky/gpt4free 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 67101 --> 67264
    line [67114, 67119, 67127, 67131, 67146, 67147, 67150, 67154, 67153, 67157, 67170, 67179, 67187, 67189, 67200, 67213, 67211, 67223, 67225, 67234, 67236, 67244, 67247, 67248, 67245, 67251]
```

2026-11-27 67,114 → 2026-12-26 67,251（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `99735aaea5a7` · [字段定义](../../DATASET.md)*
