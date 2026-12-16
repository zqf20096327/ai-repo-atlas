# xtekky/gpt4free

⭐ 67,213 · Python · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/xtekky/gpt4free) · [官网](https://t.me/g4f_channel) · 组织维护

**为开发者聚合多个可用 LLM 提供方的客户端与 API 网关**

社区驱动的多提供方聚合项目：将多个可访问的 LLM 与媒体生成提供方适配为统一接口，提供 OpenAI 兼容的 REST API（FastAPI）、Python 同步/异步客户端、浏览器 JS 客户端、可选本地 Web GUI、CLI 以及 MCP server（提供网页搜索、抓取与图像生成工具）。支持 Docker 全量/精简镜像与 PyPI 安装，另含 Rust 重写的服务端/CLI 版本；部分提供方适配需要 Chrome/Chromium 浏览器自动化。GPL v3 许可。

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

- 聚合多提供方适配器（LLM、媒体生成、本地推理后端）
- 提供 OpenAI 兼容 REST API 与 Python/JS 客户端
- 内置 MCP server，可接入 Claude Desktop 使用搜索/抓取/图像生成工具
- 支持 Docker 全量与 slim 镜像（x86_64 与 arm64）

## 适用场景

- 用一个统一客户端调用多个 LLM 提供方
- 本地启动 Web GUI 进行对话与图像生成
- 通过 OpenAI 兼容 API 接入自有应用
- 把网页搜索、抓取能力以 MCP 工具形式接入 AI 助手

## 场景标签

`聊天机器人` `图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: GPT4Free (g4f) is a community-driven project that aggregates multiple accessible providers and interfaces to make w
> L33: - FastAPI-based OpenAI-compatible API (Inference API).

## 星数曲线

```mermaid
xychart-beta
    title "xtekky/gpt4free 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 67064 --> 67226
    line [67077, 67080, 67081, 67086, 67090, 67096, 67100, 67097, 67110, 67114, 67119, 67127, 67131, 67146, 67147, 67150, 67154, 67153, 67157, 67170, 67179, 67187, 67189, 67200, 67213]
```

2026-11-17 67,077 → 2026-12-16 67,213（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `90743ad26d4f` · [字段定义](../../DATASET.md)*
