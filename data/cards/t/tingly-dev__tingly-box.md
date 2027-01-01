# tingly-dev/tingly-box

⭐ 395 · Go · MPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/tingly-dev/tingly-box) · [官网](https://tingly-dev.github.io/tingly-box/) · 组织维护 · 中文 README

**统一 AI 网关：让任何 agent 接入任何模型并管理团队用量**

以 Go 编写的 AI 网关与团队管理工具：提供统一端点，在 Anthropic/OpenAI 协议间双向转换，支持为 Claude Code、OpenCode、Codex、Xcode 等客户端一键配置；按成本、速度或自定义策略做智能路由，支持 API key 与 OAuth 两种凭证方式。团队功能内置共享端点、成员专属密钥、按人用量统计；另有 MCP 工具、图像生成 API、经 Telegram/钉钉/飞书/企微等 IM 远程控制 agent、以及 Dashboard 用量分析。通过 npm、npx 或 Docker 安装，Web UI 默认端口 12580。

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

- 统一端点双向转换 Anthropic/OpenAI 协议，任意 agent 接任意模型
- 团队共享端点：成员专属密钥、按用户数据隔离与用量追踪
- OAuth 接入 Claude Code 配额，可在 OpenAI 兼容工具中使用
- 经 Telegram/微信/钉钉/飞书/Lark 等平台远程控制 agent

## 适用场景

- 为团队统一管理多个模型供应商与成员密钥用量
- 为 Claude Code/Codex 等编码 agent 一键切换模型配置
- 把自托管推理服务（vLLM/Ollama 等）纳入同一网关
- 通过 IM 机器人远程下发任务给运行中的 agent

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: Tingly Box **connects any agent to any model** — for you and your whole team, with built-in power-ups.
> L20:  * Unified endpoint for AI — bridge any providers, with protocols translated both ways
> L26:  * Shared team endpoint with centrally managed model rules

## 星数曲线

```mermaid
xychart-beta
    title "tingly-dev/tingly-box 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 382 --> 396
    line [383, 384, 385, 389, 390, 391, 392, 394, 395, 395]
```

2026-12-03 383 → 2027-01-01 395（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0d8fa2f64334` · [字段定义](../../DATASET.md)*
