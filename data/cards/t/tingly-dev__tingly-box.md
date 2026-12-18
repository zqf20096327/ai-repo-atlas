# tingly-dev/tingly-box

⭐ 392 · Go · MPL-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/tingly-dev/tingly-box) · [官网](https://tingly-dev.github.io/tingly-box/) · 组织维护 · 中文 README

**给个人与团队的 AI 网关：让任意 agent 接任意模型**

以 Go 编写的 AI 网关与工作台：将各模型提供商统一到单一端点，协议双向转换，支持 Claude Code、OpenCode、Codex、Xcode 等客户端一键配置；提供智能路由（按成本/速度/自定义策略）、团队共享端点与按成员密钥及用量统计、Image API、以及经 Telegram/钉钉/飞书等 IM 远程控制 agent。通过 npm、npx 或 Docker 分发，附带 Web 管理界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一端点连接任意 agent 与任意模型，协议双向转换
- 团队管理：共享端点、按成员密钥与用量追踪
- 智能路由按成本、速度或自定义策略跨模型分发
- 经 Telegram/微信/企业微信/飞语/钉钉等 IM 远程控制 agent

## 适用场景

- 为团队提供统一模型端点并按成员追踪用量
- 让 Claude Code 等编码 agent 在多个模型间切换
- 把自托管推理服务器接入统一网关
- 通过手机 IM 远程查看和操控 agent 任务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: Tingly Box **connects any agent to any model** — for you and your whole team, with built-in power-ups.
> L20:  * Unified endpoint for AI — bridge any providers, with protocols translated both ways
> L26:  * Shared team endpoint with centrally managed model rules

## 星数曲线

```mermaid
xychart-beta
    title "tingly-dev/tingly-box 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 381 --> 393
    line [382, 383, 384, 385, 389, 390, 391, 392]
```

2026-11-19 382 → 2026-12-18 392（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `a5040906aff1` · [字段定义](../../DATASET.md)*
