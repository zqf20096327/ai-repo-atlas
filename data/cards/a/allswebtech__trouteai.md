# allswebtech/trouteai

⭐ 28 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/allswebtech/trouteai) · [官网](https://www.allsweb.com/trouteai) · 个人维护

**自托管 AI 网关：统一 API 接入 290+ 模型提供商并自动回退**

以 npm 包分发的自托管 LLM 网关与路由器（MIT 许可，Node.js + SQLite）：在 Web 仪表盘中添加提供商账户或 API key，创建 API key，使任何 OpenAI 或 Anthropic 兼容的应用指向同一 base URL。核心机制是 combo——一个模型名按顺序、轮询、加权、成本优化等 17+ 策略尝试多个模型，在报错或用量上限时回退；账户用量耗尽后自动跳过待重置。仪表盘提供请求日志、token 用量与成本估算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个端口同时提供 OpenAI 与 Anthropic 两种 API 格式
- combo 路由：17+ 策略，报错与用量上限时自动回退
- 为编码 agent 适配：Claude Code 模型发现、thinking 透传与上下文限制错误措辞
- 本地运行，凭据静态加密，无遥测

## 适用场景

- 给 Claude Code、Codex CLI 等编码工具统一接入多个模型账户
- 多个提供商账户之间自动故障回退与用量额度轮换
- 自托管环境集中记录各应用的模型调用与成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L49: **Your AI. Your Models. Your Rules.** TRouteAI is a free, open-source (MIT), self-hosted AI
> L52: Anthropic SDKs, and other tools. A **combo** is one model name that tries several provider models

## 星数曲线

```mermaid
xychart-beta
    title "allswebtech/trouteai 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-12", "2026-12-19"]
    y-axis "stars" 27 --> 37
    line [36, 29, 28, 28]
```

2026-11-26 36 → 2026-12-19 28（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e940c230aadd` · [字段定义](../../DATASET.md)*
