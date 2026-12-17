# xtekky/gpt4free

⭐ 67,211 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/xtekky/gpt4free) · [官网](https://t.me/g4f_channel) · 个人维护

**聚合多 provider 免费接入 LLM 的客户端与 API 服务**

社区驱动的项目，聚合多个可访问的 provider，为 LLM 与媒体生成模型提供统一入口。包含 Python 同步/异步客户端库、可选本地 Web GUI、FastAPI 实现的 OpenAI 兼容 REST API、浏览器 JS 客户端，以及图像/音频/视频生成工具。另提供 MCP 服务器供 Claude Desktop 等 AI 助手调用 web 搜索、网页抓取与图像生成能力；服务器、CLI 与 GUI 后端有 Rust 重写版本。运行依赖 Python 3.10+，部分 provider 需 Chrome/Chromium 浏览器自动化。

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

- OpenAI 兼容 REST API（FastAPI）与 Python/JavaScript 客户端
- MCP 服务器提供 web_search/web_scrape/image_generation 工具
- Docker 完整版与 slim 镜像（x86_64/arm64），含沙箱桌面镜像
- Rust 版本提供服务器、CLI 与 Tauri 桌面/Android 应用

## 适用场景

- 用统一客户端库调用多个 LLM provider
- 本地部署 OpenAI 兼容 API 供应用接入
- 为 Claude Desktop 挂载 web 搜索与图像生成 MCP 工具
- 浏览器端 JS 客户端无需后端直接调用

## 场景标签

`网页抓取` `图像生成` `视频生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: GPT4Free (g4f) is a community-driven project that aggregates multiple accessible providers and interfaces to make w
> L33: - FastAPI-based OpenAI-compatible API (Inference API).
> L233: ### MCP Server

## 星数曲线

```mermaid
xychart-beta
    title "xtekky/gpt4free 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 67067 --> 67226
    line [67080, 67081, 67086, 67090, 67096, 67100, 67097, 67110, 67114, 67119, 67127, 67131, 67146, 67147, 67150, 67154, 67153, 67157, 67170, 67179, 67187, 67189, 67200, 67213, 67211]
```

2026-11-18 67,080 → 2026-12-17 67,211（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `543d872e9163` · [字段定义](../../DATASET.md)*
