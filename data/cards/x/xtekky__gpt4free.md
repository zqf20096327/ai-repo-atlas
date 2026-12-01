# xtekky/gpt4free

⭐ 67,131 · Python · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/xtekky/gpt4free) · [官网](https://t.me/g4f_channel) · 个人维护

**聚合多个可访问 LLM 提供商的客户端与推理网关**

社区驱动的多提供商聚合项目：通过提供商适配层接入多种 LLM 与媒体生成模型，提供 Python/异步客户端、可选本地 Web GUI、OpenAI 兼容的 FastAPI 推理接口、浏览器 JS 客户端与 Docker 镜像。附带 MCP 服务器（web 搜索、抓图、图像生成）供 Claude 类助手接入。要求 Python 3.10+，部分提供商需 Chrome/Chromium 浏览器自动化；许可证为 GPL v3。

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

- OpenAI 兼容 REST API 与 Python/JS 客户端
- 多提供商适配（LLM、媒体生成、本地推理后端）
- 内置 MCP 服务器，支持 stdio 与 HTTP 模式
- Docker 完整/精简镜像及 sandbox 桌面部署方式

## 适用场景

- 用统一客户端代码调用多个 LLM 提供商
- 本地部署 OpenAI 兼容的推理 API 供应用接入
- 通过 MCP 为 AI 助手添加搜索/抓取/图像生成工具

## 场景标签

`聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: GPT4Free (g4f) is a community-driven project that aggregates multiple accessible providers and interfaces to make w
> L27: - FastAPI-based OpenAI-compatible API (Inference API).
> L30: - Multi-provider adapters (LLMs, media providers, local inference backends).

## 星数曲线

```mermaid
xychart-beta
    title "xtekky/gpt4free 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 66899 --> 67152
    line [66950, 66953, 66955, 66964, 66978, 66920, 67021, 67023, 67033, 67051, 67048, 67059, 67063, 67077, 67080, 67081, 67086, 67090, 67096, 67100, 67097, 67110, 67114, 67119, 67127, 67131, 67131]
```

2026-10-29 66,950 → 2026-12-01 67,131（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cf656ef238a9` · [字段定义](../../DATASET.md)*
