# xtekky/gpt4free

⭐ 67,157 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/xtekky/gpt4free) · [官网](https://t.me/g4f_channel) · 组织维护

**多供应商 LLM 聚合接入库：提供 GUI、API 与客户端**

GPT4Free (g4f) 是社区维护的 Python/JS 项目，聚合多个可访问的 provider，提供 OpenAI 兼容的 FastAPI 推理 API、本地 web GUI、CLI、Python 同步/异步客户端与浏览器 JS 客户端，另含图像/音频/视频生成工具、MCP 服务器（web 搜索/网页抓取/图像生成工具）及 Rust 重写的服务端与桌面/Android 应用。安装支持 PyPI、Docker（full/slim）与源码；部分 provider 依赖 Chrome/Chromium 浏览器自动化，需 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,268 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)
- 安装:pypi 包 `g4f` 月下载 71,487
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP

## 能力要点

- 聚合多 provider，提供 OpenAI 兼容 REST API 与 Python/JS 客户端
- 内置 MCP 服务器，暴露 web_search/web_scrape/image_generation 等工具
- Docker 沙箱桌面镜像预装 100+ AI 工具，带出口防火墙限制内网访问
- Rust 重写的 server/CLI/桌面应用（Tauri）位于 rust/ 目录

## 适用场景

- 通过统一 API 接入多个 LLM 供应商
- 本地运行 web GUI 进行对话与媒体生成
- 把 g4f 的搜索/抓取/绘图工具接入 Claude Desktop 等 MCP 客户端
- 在浏览器中直接用 JS 客户端调用而无需后端

## 场景标签

`聊天机器人` `图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: GPT4Free (g4f) is a community-driven project that aggregates multiple accessible providers and interfaces to make w
> L33: - FastAPI-based OpenAI-compatible API (Inference API).
> L36: - Multi-provider adapters (LLMs, media providers, local inference backends).

## 星数曲线

```mermaid
xychart-beta
    title "xtekky/gpt4free 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 67008 --> 67167
    line [67021, 67023, 67033, 67051, 67048, 67059, 67063, 67077, 67080, 67081, 67086, 67090, 67096, 67100, 67097, 67110, 67114, 67119, 67127, 67131, 67146, 67147, 67150, 67154, 67153, 67153]
```

2026-11-08 67,021 → 2026-12-08 67,153（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `63dda890a0a4` · [字段定义](../../DATASET.md)*
