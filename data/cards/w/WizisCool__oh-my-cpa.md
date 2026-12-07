# WizisCool/oh-my-cpa

⭐ 532 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/WizisCool/oh-my-cpa) · [官网](https://omc.junze.dev) · 个人维护 · 中文 README

**CLIProxyAPI 的自托管 Web 管理控制台：集中 OAuth、路由与用量观测**

面向 CLIProxyAPI v8+ 的自托管 Web 控制台与可观测层，基于 shadcn/ui 构建，提供桌面与移动端布局。集中管理 API 连接、OAuth 账号与可视化路由，提供实时请求记录（延迟/Token/成本）、基于 OpenRouter 价格表的计费分析、配额窗口预热，以及内置 Agent/MCP 操作能力。安全机制包括 AES-GCM 加密、审计日志与写前配置备份。以单个 Go 二进制（内嵌 React SPA + SQLite）分发，Docker Compose 或独立二进制部署，依赖外部 CLIProxyAPI 实例运行。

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

- 实时请求流与逐请求的延迟/Token/成本记录，可按模型/提供方/状态过滤
- OpenRouter 价格表匹配、渠道乘数与自定义分层的计费分析，支持 11 种货币
- OAuth 账号配额追踪与配额窗口预热调度
- 内置对话式 Agent 与 MCP 工作流，操作需人工批准

## 适用场景

- 集中管理 CLIProxyAPI 的多个上游 API 连接与 OAuth 账号
- 追踪 LLM 网关的请求量、费用与各模型 30 天支出
- 通过可视化路由层级调整模型流量分配
- 用 Agent 以自然语言查询用量并执行控制台操作

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L30: **Oh My CPA** (OMC) is a self-hosted web console and observability layer for
> L109: - **Gateway & Routing**: Manage API connections for Codex, Claude, Gemini, Meta Muse, xAI, Vertex AI, DeepSeek, an
> L122: - **Single binary**: Embedded SPA + Go control plane, one replica per local SQLite WAL directory.

## 星数曲线

```mermaid
xychart-beta
    title "WizisCool/oh-my-cpa 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 202 --> 562
    line [232, 347, 360, 365, 380, 385, 402, 438, 451, 459, 463, 467, 469, 476, 479, 485, 492, 499, 502, 507, 509, 511, 518, 522, 525, 529, 532]
```

2026-11-07 232 → 2026-12-07 532（+300）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f1c3baec3a1c` · [字段定义](../../DATASET.md)*
