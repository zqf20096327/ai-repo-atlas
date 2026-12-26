# zexadev/gemini-web2api-go

⭐ 1,369 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/zexadev/gemini-web2api-go) · 个人维护 · 中文 README

**把 Gemini 网页端反代成 OpenAI 兼容 API 的自托管网关**

用 Go 编写的自托管代理，逆向 gemini.google.com 网页协议，对外提供 OpenAI 兼容接口、Gemini 原生格式接口和 MCP 工具，不需 Google API key。机制上靠 Chrome TLS 指纹模拟、Cookie 池（自动续期、最久未用轮转）、代理池（熔断、独立限流槽）维持访问；strict_model 防止静默降级。管理面板为中文，支持 SQLite/MySQL/PostgreSQL，prompt 与回复内容不入库。部分模型（4 Neon/4 Carbon）需要付费账号 cookie。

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

- 单 Go 二进制 + distroless 容器镜像，交叉编译 6 平台
- Cookie 池自动续期轮转，代理池按 IP 独立限流
- OpenAI 兼容 + Gemini 原生 + /v1/videos 视频生成 + MCP server 同端口
- 中文管理面板：请求记录/代理池/Cookie 池/配额查询

## 适用场景

- 让 Cherry Studio/Cursor/dify 等兼容客户端接入 Gemini 网页端模型
- 多 Google 账号 Cookie 池轮转分摊网页端配额
- 通过 MCP 工具在 Claude Desktop 里调用联网搜索/生图/视频生成

## 场景标签

`模型网关` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Gemini web → OpenAI-compatible API.** A self-hosted proxy that turns the free gemini.google.com web app into `/v1/
> L18: 把 Google Gemini 网页端反代成 OpenAI 兼容 API，同一端口还提供 Gemini 原生接口和 MCP 工具。**单二进制**，**零账号**（匿名可跑），**Chrome 146 真指纹**，**SQLite
> L33: 不是 Google 官方 API（generativelanguage.googleapis.com）的二次封装——**直接反代浏览器协议**，所以**不需要 Google API Key、不需要付费配额**。

## 星数曲线

```mermaid
xychart-beta
    title "zexadev/gemini-web2api-go 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1024 --> 1400
    line [1055, 1065, 1071, 1090, 1108, 1130, 1139, 1156, 1167, 1172, 1186, 1209, 1227, 1238, 1243, 1257, 1274, 1278, 1295, 1312, 1326, 1334, 1339, 1348, 1355, 1361, 1369]
```

2026-11-27 1,055 → 2026-12-26 1,369（+314）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3a8ed822f40e` · [字段定义](../../DATASET.md)*
