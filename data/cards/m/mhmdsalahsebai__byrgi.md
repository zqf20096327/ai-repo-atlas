# mhmdsalahsebai/byrgi

⭐ 29 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/mhmdsalahsebai/byrgi) · [官网](https://byrgi.vercel.app) · 个人维护

**自托管 LLM 部署平台：服务器部署、网关与 Agent 工具白名单**

Byrgi 是一个自托管 AI 基础设施平台：用户注册自有服务器（节点外拨连接、无需入站 SSH），以 Docker 应用或 Hugging Face/ModelScope/S3/本地权重形式用 vLLM 部署模型，支持蓝绿发布与类型化失败报告；前置 LiteLLM 网关提供按项目 API key、限流、预算与用量追踪；另含 Docker MCP 网关的工具白名单、Agent 运行与调用审计日志。控制面由 Next.js 面板、Go API 与 PostgreSQL 组成，通过脚本脚本化启动，可选域名接入 Caddy + Let's Encrypt。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- vLLM 模型部署支持 HF/ModelScope/S3/本地四种权重来源，含校验和与 VRAM 校验
- LiteLLM 网关提供 per-project API key、限流、预算与用量同步
- Docker MCP 网关按项目环境维护工具白名单并记录每次工具调用审计
- 托管供应商（OpenAI、Anthropic、Gemini 等）可经同一项目 key 接入网关

## 适用场景

- 在自己的 GPU 服务器上部署开源模型并对外提供 OpenAI 兼容 API
- 按项目隔离管理 API key、用量与预算
- 为 AI 工具提供带白名单与审计的 MCP 工具接入

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Self-hosted AI infrastructure on servers you own.** Deploy open models with vLLM, put an OpenAI-compatible gateway
> L9: - **Gateway**: LiteLLM with per-project API keys, rate limits, budgets, usage tracking and model management
> L13: - **Dashboard**: accounts and roles, 2FA, one-click model templates, a playground, and an MCP server for your AI to

## 星数曲线

```mermaid
xychart-beta
    title "mhmdsalahsebai/byrgi 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-22"]
    y-axis "stars" 5 --> 31
    line [7, 21, 23, 25, 27, 29, 29]
```

2026-11-30 7 → 2026-12-22 29（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b32a60033a1f` · [字段定义](../../DATASET.md)*
