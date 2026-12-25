# ThreeFish-AI/coding-proxy

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ThreeFish-AI/coding-proxy) · [官网](https://threefish-ai.github.io/) · 组织维护 · 中文 README

**为 Claude Code 等编程代理提供多厂商链式故障转移的透明代理**

以 Anthropic Messages API 兼容端点形式运行的本地代理（FastAPI + httpx，异步单机部署）：客户端仅需改写 ANTHROPIC_BASE_URL 即可接入。核心机制为 N 级厂商链式故障转移，每个厂商节点带独立熔断器与配额守护；支持 Anthropic↔Gemini、Anthropic↔OpenAI 双向协议与流式转换、模型名映射、会话绑定；内置 SQLite 本地监控、Token 用量统计 CLI 与可热更新的配置 Dashboard。面向使用 Claude Code 或 PI 等编程代理的开发者；文档目前主要为中文；要求 Python 3.12+ 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- N 级厂商链式故障转移，每节点独立熔断器与配额守护
- Anthropic↔Gemini / OpenAI 双向协议与 SSE 转换，跨厂商保留会话亲和与工具调用映射
- CLI 覆盖 OAuth 登录、状态、会话绑定与 Token 用量统计；配置存于加密 SQLite 并可 Dashboard 热更新
- 单机部署，不依赖 Redis 或消息队列

## 适用场景

- 主用厂商触发限流、配额用尽或过载时自动切换到备用厂商
- 让 Claude Code / PI 直接复用 GitHub Copilot、GLM 等编码计划额度
- 按日/周/月统计各厂商与模型的 Token 花费与延迟
- 通过 Dashboard 在线调整厂商链顺序与模型映射

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: **coding-proxy** was forged in the developer fires to terminate these exact pain points. Serving as a **purely tran
> L27: - **🔄 Universal Alchemy (Formats & Models)**: Native support for two-way request/streaming (SSE) translation betwee
> L40: uv tool install coding-proxy

## 星数曲线

```mermaid
xychart-beta
    title "ThreeFish-AI/coding-proxy 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-06", "2026-12-24", "2026-12-25"]
    y-axis "stars" 19 --> 22
    line [20, 21, 20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e35cac1bcab2` · [字段定义](../../DATASET.md)*
