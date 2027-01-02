# ikhsan3adi/gemini-web2api

⭐ 100 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ikhsan3adi/gemini-web2api) · 个人维护

**把 Gemini 网页版转成 OpenAI/Anthropic 兼容 API 的 Go 代理**

Go 编写的代理服务，将 Gemini 网页接口包装为三类 API：OpenAI 兼容（chat/completions、responses）、Anthropic Messages（含 SSE 流式）与 Google 原生 v1beta 端点。提供多账号池（每账号独立 cookie/代理、冷却故障转移）、/admin 管理 UI 与 REST 管理接口、有状态会话（上下文压缩与滚动）、图像/音频/文件输入、TLS 模拟，工具调用通过提示词模拟实现。以单一静态二进制分发，支持后台运行与 Docker。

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

- 同时暴露 OpenAI、Anthropic Messages、Google 原生三套兼容端点
- 多账号池：每账号独立 cookie/代理，冷却故障转移，带 /admin UI 与 REST 管理接口
- 有状态会话延续 Gemini 网页线程，含上下文压缩与滚动
- 单静态二进制、无数据库，支持后台运行与 Docker 部署

## 适用场景

- 用 Claude Code、Codex CLI、Gemini CLI 等编码代理接入 Gemini 网页账号
- 让 Cherry Studio、ChatBox 等任意 OpenAI 兼容客户端使用本地代理端点
- 管理多个 Gemini 账号 cookie 并在账号间自动故障转移

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Go proxy that turns the Gemini web interface into OpenAI-compatible, Anthropic Messages and Google native APIs. Sing
> L13: - OpenAI-compatible `/v1/chat/completions`, `/v1/models` and `/v1/responses` (Codex CLI).
> L16: - Multi-account pool with per-account cookies, proxies and `auth_user`, failover with cooldown, a `/admin` web UI, 

## 星数曲线

```mermaid
xychart-beta
    title "ikhsan3adi/gemini-web2api 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 65 --> 103
    line [68, 70, 71, 72, 74, 73, 75, 76, 79, 82, 86, 89, 91, 94, 97, 98, 100, 100]
```

2026-12-04 68 → 2027-01-02 100（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c7f02e7ead82` · [字段定义](../../DATASET.md)*
