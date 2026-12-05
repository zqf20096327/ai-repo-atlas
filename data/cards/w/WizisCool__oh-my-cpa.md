# WizisCool/oh-my-cpa

⭐ 525 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/WizisCool/oh-my-cpa) · [官网](https://omc.junze.dev) · 个人维护 · 中文 README

**CLIProxyAPI v8+ 的自托管 Web 管理控制台与可观测层**

面向自托管 CLIProxyAPI v8+ 的 Web 控制台：集中管理 provider、OAuth 账号与可视化路由，提供实时请求记录（延迟/token/成本）、基于 OpenRouter 价格表的计费分析与多种货币显示，并内置对话式 Agent 与 MCP 工作流。安全机制包括 AES-GCM 加密存储、审计日志与写入前配置备份。单二进制（Go 控制面 + 内嵌 React SPA）+ SQLite WAL，支持 Docker Compose、独立二进制或并行于已有 CPA 实例部署，提供桌面与移动端布局。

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

- 实时请求记录：按模型/provider/key/状态/成本过滤，SSE 流式展示
- OpenRouter 价格表匹配、渠道倍率与自定义分层的成本分析
- OAuth 账号状态与配额窗口预热管理
- 内置对话 Agent 可查询用量并经人工批准操作控制台

## 适用场景

- 统一管理多个 LLM provider 与 OAuth 账号的网关流量
- 追踪各模型/key 的用量、配额与 30 天成本
- 通过可视化路由与 Model Playground 调整模型调度
- 通过 Agent/MCP 以对话方式操作网关控制台

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L30: **Oh My CPA** (OMC) is a self-hosted web console and observability layer for
> L102: - **Gateway & Routing**: Manage Codex, Claude, Gemini, Meta Muse, xAI, Vertex AI, DeepSeek, and OpenAI-compatible 

## 星数曲线

```mermaid
xychart-beta
    title "WizisCool/oh-my-cpa 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 203 --> 554
    line [293, 232, 347, 360, 365, 380, 385, 402, 438, 451, 459, 463, 467, 469, 476, 479, 485, 492, 499, 502, 507, 509, 511, 518, 522, 525]
```

2026-11-02 293 → 2026-12-05 525（+232）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `12fe30570ed2` · [字段定义](../../DATASET.md)*
