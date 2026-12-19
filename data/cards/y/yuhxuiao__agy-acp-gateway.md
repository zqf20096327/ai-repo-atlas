# yuhxuiao/agy-acp-gateway

⭐ 40 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yuhxuiao/agy-acp-gateway) · 个人维护 · 中文 README

**将 Antigravity CLI 转成 Anthropic/OpenAI/Gemini API 的 Go 网关**

单二进制 Go 网关，把官方 Google Antigravity CLI（agy）与 Google AI Ultra 第三方 OAuth（pi-ultra/*）转为标准 Anthropic、OpenAI、Gemini 协议 API，并在 :18890 提供多协议端点、:18891 提供多账号 Web 管理控制台。支持双官方上游通道、每账号独立代理与配额监控、Quota-Balanced 调度与自动故障转移；核心网关无运行时依赖，支持 Docker Compose 部署与源码构建（Go 1.26+）。需本机安装官方 agy CLI 并完成 Google OAuth 登录方可使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 agy ACP 与 pi-ultra OAuth 转为 Anthropic/OpenAI/Gemini 四种 API 协议
- 多账号池：独立代理、配额监控、Quota-Balanced/round-robin 等调度策略
- 单静态二进制、内置 Web UI，核心网关零运行时依赖
- 支持文本 PDF、图片输入及可选扫描件/音视频转发

## 适用场景

- 让 Claude Code、Codex 等客户端接入 Antigravity / Google AI Ultra 配额
- 团队统一管理多个 Google 账号与配额调度
- 为 OpenAI SDK 或 Gemini CLI 提供本地兼容端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Turn the official Google Antigravity CLI (<code>agy</code>) and Google AI Ultra third-party OAuth (<code>pi-ultra/*
> L24: - **Multi-Protocol APIs (`:18890`)**: Anthropic `/v1/messages`, OpenAI `/v1/chat/completions` and `/v1/responses`, 
> L27: - **Multi-Account Pool (`:18891`)**: Manage multiple Google accounts across both lanes in one console, with per-acc

## 星数曲线

```mermaid
xychart-beta
    title "yuhxuiao/agy-acp-gateway 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 42
    line [6, 7, 9, 10, 12, 13, 15, 22, 26, 27, 29, 31, 32, 33, 34, 36, 37, 38, 39, 39]
```

2026-11-20 6 → 2026-12-19 39（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e0bf4d284ff0` · [字段定义](../../DATASET.md)*
