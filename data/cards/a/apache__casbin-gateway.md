# apache/casbin-gateway

⭐ 657 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/apache/casbin-gateway) · [官网](https://gateway.casbin.org) · 组织维护 · 中文 README

**本机 AI 编码代理与模型 API 的统一网关：监控、鉴真、限权与切换**

以 Go 编写的本地网关与桌面应用：将 Claude Code、Codex、Cursor 等约 30 种编码代理指向 44 家模型供应商的单一端点，提供供应商切换与故障回退、A–F 级 API 真实性探测评分、基于 Casbin 策略的按代理权限控制、从代理自身 transcript 读取的用量与 prompt 记录，以及代理的安装/升级/回滚管理。一条命令安装，数据存本地 SQLite，无数据库、Go、Node 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- A–F 级 API 真实性探测，直接询问上游供应商
- 约 40 项按代理的工具/模型/供应商开关，编译为 Casbin 策略并在每次请求执行
- 44 家供应商预设，支持任意 OpenAI/Anthropic 兼容 base URL
- 从代理自身 transcript 读取用量，覆盖未经过网关的请求

## 适用场景

- 核验中转商提供的 API key 背后是否为宣称的模型
- 为多台编码代理统一管理供应商、密钥与用量
- 某家供应商配额耗尽或故障时自动切换到下一家
- 按代理粒度限制可调用的工具、模型与供应商

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L96: - **Is that API key what it was sold as?** A reseller can serve a cheaper model, fake a cache hit, or quietly drop 
> L98: - **One place for all of them.** Point Claude Code, Codex, Cursor, Gemini CLI and the rest at any of 44 model vendo
> L201: - **Say what each agent may do** — around forty switches per agent, in groups, over its tools, models and provider

## 星数曲线

```mermaid
xychart-beta
    title "apache/casbin-gateway 星数(近 11 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 648 --> 658
    line [649, 650, 649, 650, 652, 653, 654, 655, 656, 657, 657]
```

2026-11-14 649 → 2026-12-13 657（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `201a968b0008` · [字段定义](../../DATASET.md)*
