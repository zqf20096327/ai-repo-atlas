# MoyuFamily/ai-relay

⭐ 131 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/MoyuFamily/ai-relay) · [官网](https://airelay.moyuday.com) · 组织维护 · 中文 README

**为个人用户提供统一的 LLM API 网关，聚合多上游、路由、密钥轮换与故障转移**

轻量级个人 AI API 网关：将官方 API 与第三方 NewAPI/OneAPI 中转聚合为统一端点，提供 Tier 1→2→3 成本优先路由、同模型池、provider/model 指定与余额探测。三协议引擎支持 OpenAI、Claude、Gemini 原生端点互译，面向 Claude Code、Codex、Antigravity 等客户端。可靠性机制包括多密钥加权轮换、429 指数冷却、402/401 密钥隔离与 Webhook 告警。部署方式：Cloudflare Workers、Vercel、Docker（VPS/NAS）与本地 npm CLI（airelay），提供可视化 Admin Console 与只读在线演示。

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

- 三协议引擎：OpenAI、Claude、Gemini 原生端点互译
- 多密钥加权轮换、429 指数冷却、402/401 密钥隔离与告警
- 支持 Cloudflare Workers、Vercel、Docker、本地 CLI 四种部署方式
- 聚合 NewAPI/OneAPI 第三方中转，统一余额探测

## 适用场景

- 把多个 LLM 上游密钥聚合成一个统一 API 端点
- 在 VPS 或 NAS 上用 Docker 自托管 API 网关
- 为 Claude Code / Codex 配置统一的本地网关与密钥轮换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Lightweight personal AI API gateway — one endpoint for all your LLM providers**
> L110: - **Tri-Protocol Engine (OpenAI + Claude + Gemini Native)**: Seamless cross-protocol translation across `/v1/chat/
> L111: - **Built for Reliability**: Multi-key weighted rotation, `429` exponential cooldown / `Retry-After`, automatic `4

## 星数曲线

```mermaid
xychart-beta
    title "MoyuFamily/ai-relay 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-14", "2026-11-21", "2026-12-09"]
    y-axis "stars" 130 --> 134
    line [132, 133, 132, 131, 131]
```

2026-11-10 132 → 2026-12-09 131（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ca499382ac5d` · [字段定义](../../DATASET.md)*
