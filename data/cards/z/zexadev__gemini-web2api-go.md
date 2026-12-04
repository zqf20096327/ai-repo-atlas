# zexadev/gemini-web2api-go

⭐ 1,139 · Go · MIT · 推送 2026-12-03 · [GitHub](https://github.com/zexadev/gemini-web2api-go) · 个人维护 · 中文 README

**把 Gemini 网页端反代成 OpenAI 兼容 API 的自托管网关**

Go 编写的自托管代理，把 gemini.google.com 网页协议转换为 `/v1/chat/completions`、Gemini 原生 `/v1beta` 接口与 MCP 工具，同一端口提供，不需要 Google API key。关键机制：模拟 Chrome 146 TLS 指纹、Cookie 池多账号轮转与自动续期、代理池熔断与独立限流、`strict_model` 使模型降级时返回 429 而非静默降级；支持图像/音乐/视频生成、内置中文管理面板与 SQLite/MySQL/PostgreSQL 持久化。视频与 Neon/Carbon 模型需付费账号 cookie。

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

- 单二进制提供 OpenAI 兼容 + Gemini 原生 + MCP 三种接口
- Cookie 池多账号轮转、自动续期，代理池熔断与轮转
- strict_model 使静默降级返回 429，响应记录实际使用模型
- 视频额度跨账号换号与 5 小时滚动窗口用量查询

## 适用场景

- 给 Cherry Studio/Cursor 等 OpenAI 兼容客户端接入 Gemini 网页端模型
- 在 newapi/one-api 中建 OpenAI 类型渠道对接
- 通过 MCP 在 Claude Desktop 中调用联网搜索与生图工具

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Gemini web → OpenAI-compatible API.** A self-hosted proxy that turns the free gemini.google.com web app into `/v1/
> L18: 把 Google Gemini 网页端反代成 OpenAI 兼容 API，同一端口还提供 Gemini 原生接口和 MCP 工具。**单二进制**，**零账号**（匿名可跑），**Chrome 146 真指纹**，**SQLite
> L53: - OpenAI 兼容：`/v1/chat/completions`、`/v1/models`、`/v1/responses`

## 星数曲线

```mermaid
xychart-beta
    title "zexadev/gemini-web2api-go 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 642 --> 1184
    line [746, 750, 687, 813, 829, 836, 845, 854, 863, 874, 895, 907, 922, 941, 963, 981, 992, 1011, 1045, 1055, 1065, 1071, 1090, 1108, 1130, 1139]
```

2026-11-01 746 → 2026-12-04 1,139（+393）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `87935ad03373` · [字段定义](../../DATASET.md)*
