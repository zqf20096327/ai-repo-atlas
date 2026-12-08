# zexadev/gemini-web2api-go

⭐ 1,172 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/zexadev/gemini-web2api-go) · 个人维护 · 中文 README

**把 Gemini 网页端反代成 OpenAI 兼容 API 的自托管网关**

单 Go 二进制的自托管代理：直接反代 gemini.google.com 浏览器协议，不依赖 Google API Key。对外提供 OpenAI 兼容 `/v1/chat/completions`、Gemini 原生 `/v1beta` 接口、`/v1/videos` 异步视频生成与 `/mcp` MCP server（联网搜索/生图/音乐/视频工具）。运维机制包括 Chrome 146 TLS 指纹模拟、多账号 Cookie 池自动续期、代理池熔断轮转、strict_model 防静默降级（降级回 429）、中文管理面板与 SQLite/MySQL/PostgreSQL 持久化。匿名账号可跑，付费号 cookie 解锁更多模型；prompt 与回复内容不入库，仅存元数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一端口提供 OpenAI 兼容、Gemini 原生格式与 MCP 工具三类接口
- Cookie 池多账号轮转 + 代理池熔断，每个出口 IP 独立限流
- strict_model 防静默降级：降级回答换号重试，全池降级回 429
- 单二进制交叉编译 6 平台，内置中文管理面板与 30 天请求明细

## 适用场景

- 给 Cherry Studio / ChatBox 等本地客户端接入 Gemini 网页端模型
- 在 newapi / one-api 中建渠道统一管理模型接入
- 让 Claude Desktop / Claude Code 通过 MCP 调用联网搜索与生图工具
- 自托管视频生成任务队列并按账号额度自动换号

## 场景标签

`模型网关` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Gemini web → OpenAI-compatible API.** A self-hosted proxy that turns the free gemini.google.com web app into `/v1/
> L18: 把 Google Gemini 网页端反代成 OpenAI 兼容 API，同一端口还提供 Gemini 原生接口和 MCP 工具。**单二进制**，**零账号**（匿名可跑），**Chrome 146 真指纹**，**SQLite
> L53: - OpenAI 兼容：`/v1/chat/completions`、`/v1/models`、`/v1/responses`

## 星数曲线

```mermaid
xychart-beta
    title "zexadev/gemini-web2api-go 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 778 --> 1207
    line [813, 829, 836, 845, 854, 863, 874, 895, 907, 922, 941, 963, 981, 992, 1011, 1045, 1055, 1065, 1071, 1090, 1108, 1130, 1139, 1156, 1167, 1172, 1172]
```

2026-11-08 813 → 2026-12-08 1,172（+359）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0f02ffb73917` · [字段定义](../../DATASET.md)*
