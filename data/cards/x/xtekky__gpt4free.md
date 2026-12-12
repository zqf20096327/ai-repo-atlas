# xtekky/gpt4free

⭐ 67,179 · Python · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/xtekky/gpt4free) · [官网](https://t.me/g4f_channel) · 个人维护

**聚合多提供商接口的 LLM 客户端与服务工具，提供免费通道访问模型**

社区驱动的多提供商聚合项目：将多个可访问的 LLM 与媒体生成提供商整合为统一入口，提供 Python/JS 客户端、OpenAI 兼容的 FastAPI 推理接口、本地 Web GUI、CLI 与 Docker 镜像，并包含 MCP 服务器（联网搜索、网页抓取、图像生成工具）供 Claude Desktop 等助手调用。README 另介绍 Rust 版服务端/CLI、沙箱桌面镜像（内置 100+ AI 工具菜单与出站防火墙）及 Termux/Android 运行方式。使用部分提供商需浏览器自动化登录获取 cookies/HAR。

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

- 多提供商适配层，统一 OpenAI 兼容 REST API（FastAPI）
- 提供 Python 同步/异步客户端与浏览器端 JS 客户端
- 内置 MCP 服务器：web_search、web_scrape、image_generation 等工具
- Docker 全量/精简镜像及带 100+ 工具菜单的沙箱桌面镜像

## 适用场景

- 通过统一 API 与客户端调用多个模型提供商
- 在本地运行 Web GUI 或 OpenAI 兼容接口进行对话与图像生成
- 为 Claude Desktop 等 AI 助手接入搜索/抓取/生图 MCP 工具
- 在 Android/Termux 上运行轻量 API 沙箱

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L23: GPT4Free (g4f) is a community-driven project that aggregates multiple accessible providers and interfaces to make w
> L33: - FastAPI-based OpenAI-compatible API (Inference API).
> L36: - Multi-provider adapters (LLMs, media providers, local inference backends).

## 星数曲线

```mermaid
xychart-beta
    title "xtekky/gpt4free 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 67035 --> 67192
    line [67048, 67059, 67063, 67077, 67080, 67081, 67086, 67090, 67096, 67100, 67097, 67110, 67114, 67119, 67127, 67131, 67146, 67147, 67150, 67154, 67153, 67157, 67170, 67179]
```

2026-11-13 67,048 → 2026-12-12 67,179（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ba5d36361e7d` · [字段定义](../../DATASET.md)*
