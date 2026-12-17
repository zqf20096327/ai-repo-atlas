# zexadev/gemini-web2api-go

⭐ 1,278 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/zexadev/gemini-web2api-go) · 个人维护 · 中文 README

**自托管反代：把 Gemini 网页端变成 OpenAI 兼容 API，无需 Google API key**

用 Go 编写的自托管代理服务，逆向 gemini.google.com 网页协议，在同一端口提供 OpenAI 兼容接口（/v1/chat/completions、/v1/responses）、Gemini 原生格式接口（/v1beta）和 MCP 工具（联网搜索/生图/音乐/视频）。支持多 Google 账号 cookie 池自动续期、代理池熔断轮转、strict_model 模型降级防护、中文管理面板、SQLite/MySQL/PostgreSQL 持久化。单二进制分发，需自有 Google 账号（部分模型需付费账号 cookie）；非官方 API，依赖网页协议稳定性。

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

- OpenAI 兼容 + Gemini 原生 + /v1/videos 异步视频生成三类接口同端口提供
- Cookie 池自动续期保活 + 代理池熔断轮转，每出口 IP 独立限流
- strict_model：静默降级不算成功，换号重试，全池降级回 429
- MCP server 暴露联网搜索/生图/音乐/视频工具，复用账号池

## 适用场景

- 给 OpenAI 兼容客户端（Cherry Studio/dify/newapi）接入 Gemini 网页端模型
- 给 Claude Desktop/Cursor 等 MCP 客户端提供搜索与生图/视频工具
- 多账号管理网页端额度，避免单号限流

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: 把 Google Gemini 网页端反代成 OpenAI 兼容 API，同一端口还提供 Gemini 原生接口和 MCP 工具。**单二进制**，**零账号**（匿名可跑），**Chrome 146 真指纹**，**SQLite
> L33: 不是 Google 官方 API（generativelanguage.googleapis.com）的二次封装——**直接反代浏览器协议**，所以**不需要 Google API Key、不需要付费配额**。
> L53: - OpenAI 兼容：`/v1/chat/completions`、`/v1/models`、`/v1/responses`

## 星数曲线

```mermaid
xychart-beta
    title "zexadev/gemini-web2api-go 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 870 --> 1315
    line [907, 922, 941, 963, 981, 992, 1011, 1045, 1055, 1065, 1071, 1090, 1108, 1130, 1139, 1156, 1167, 1172, 1186, 1209, 1227, 1238, 1243, 1257, 1274, 1278]
```

2026-11-18 907 → 2026-12-17 1,278（+371）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `215328caf785` · [字段定义](../../DATASET.md)*
