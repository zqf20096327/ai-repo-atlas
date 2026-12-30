# thezillo/codex-proxy

⭐ 12 · Rust · 推送 2026-11-23 · [GitHub](https://github.com/thezillo/codex-proxy) · 个人维护

**将 ChatGPT 订阅 Codex API 转为 OpenAI 兼容接口的 Rust 代理**

基于 Rust 的单二进制反向代理：把任意 OpenAI 客户端指向它，即用 codex login 的凭据访问 chatgpt.com 的 Responses API 并自动刷新 token。提供 chat completions 翻译、Responses 透传、web search、embeddings 等端点，支持多账户池、付费 fallback、按名计量的 access 日志与 Prometheus 指标。约 3 MiB 常驻内存，无数据库。单实例规则限制同一数据目录只能跑一个进程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点（chat completions + Responses 透传），自带客户端 API key 鉴权
- TLS 指纹与请求格式模拟官方 Codex 客户端，token 自动轮换刷新
- 多账户池 + 可配置 fallback 提供方，错误时记录 failover 日志
- Prometheus 指标、结构化输出（json_schema）翻译、会话头双向中继

## 适用场景

- 让现有 OpenAI 客户端/工具走 ChatGPT 订阅的 Codex 接口
- 团队共享多个 ChatGPT 账户并按名字统计 token 花费
- 为 Codex CLI 配置自定义 provider 并保留会话连续性

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: OpenAI-compatible proxy for the Codex (ChatGPT subscription) Responses API.
> L11: - `http://<host>:8787/v1` — an OpenAI-compatible endpoint (chat completions +

## 星数曲线

```mermaid
xychart-beta
    title "thezillo/codex-proxy 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-19", "2026-12-30"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-01 11 → 2026-12-30 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ef667e1ab441` · [字段定义](../../DATASET.md)*
