# mhmdsalahsebai/byrgi

⭐ 29 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/mhmdsalahsebai/byrgi) · [官网](https://byrgi.vercel.app) · 个人维护

**自托管 AI 基础设施：在自己服务器上部署开源模型与网关**

Byrgi 是一套自托管 AI 基础设施：在自有服务器上用 vLLM 部署开源模型（GPU/CPU），前置 LiteLLM 提供兼容 OpenAI 的网关，按项目分配 API key、限流、预算与用量跟踪，并运行带 MCP 工具白名单的 Agent。控制平面由 Next.js 仪表盘、Go API 与 PostgreSQL 组成，节点通过向外拨号的 agent 接入，支持蓝绿发布、模型许可证门控、校验和验证下载、审计日志。模型来源支持 Hugging Face、ModelScope、S3 与本地目录，也可注册托管提供商模型走同一套 key。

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

- vLLM 部署开源模型，蓝绿发布与类型化失败报告
- LiteLLM 网关：按项目 API key、限流、预算与用量统计
- Docker MCP Gateway 每项目工具白名单与调用审计
- 模型来源支持 Hugging Face/ModelScope/S3/本地目录

## 适用场景

- 在自有 GPU 服务器上部署开源模型并对外提供 API
- 给团队按项目分发 API key 并控制预算与限流
- 运行受工具白名单约束的 Agent 并审计每次工具调用

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Self-hosted AI infrastructure on servers you own.** Deploy open models with vLLM, put an OpenAI-compatible gateway
> L9: - **Gateway**: LiteLLM with per-project API keys, rate limits, budgets, usage tracking and model management

## 星数曲线

```mermaid
xychart-beta
    title "mhmdsalahsebai/byrgi 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 5 --> 31
    line [7, 21, 23, 25, 27, 29, 29]
```

2026-11-30 7 → 2026-12-11 29（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `60d21749888b` · [字段定义](../../DATASET.md)*
