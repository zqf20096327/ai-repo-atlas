# synergyai-nl/svelte-langgraph

⭐ 14 · TypeScript · Unlicense · 推送 2026-12-11 · [GitHub](https://github.com/synergyai-nl/svelte-langgraph) · [官网](https://svelte-langgraph-demo.synergyai.nl/) · 组织维护

**面向 LangGraph Agent 的 SvelteKit LLM 前端模板**

基于 SvelteKit + TypeScript + Tailwind/shadcn-bits-ui 的 LLM 聊天前端，对接由 Aegra（开源自托管 Agent Protocol 服务器）运行的 LangGraph 工作流，后端为 Python 3.12 + PostgreSQL。内置 OIDC 认证（Better Auth + JWKS 验证 JWT access token）、Paraglide-JS 多语言、可折叠的推理/thinking token 展示，支持 OpenAI 兼容的多提供商配置，含 OIDC mock provider 与 e2e 测试。安装依赖 Proto/moon 工具链，支持 Docker 或本地 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SvelteKit 前端对接 Aegra/LangGraph Agent Protocol 后端
- OIDC 认证链路：JWT access token 校验、刷新与 mock provider
- 支持 OpenAI/OpenRouter/Ollama 等 OpenAI 兼容提供商及推理 token 展示
- Paraglide-JS 多语言与 OpenTelemetry/Langfuse 追踪可选配置

## 适用场景

- 为 LangGraph Agent 快速搭建带认证的 Web 聊天界面
- 自托管部署一个可多语言、多模型切换的 LLM 前端
- 在本地用 mock OIDC 开发测试认证流程

## 场景标签

 · 领域:LLM 基础设施/前端模板

## 证据(README 行号)

> L7: Opinionated SvelteKit-based LLM frontend for LangGraph agents, served by Aegra — an open-source, self-hosted Agent P
> L14: - **Backend**: Python 3.12 + Aegra (open-source Agent Protocol server) running LangGraph workflows, backed by Postg
> L99: This application supports multiple OpenAI-compatible providers. Configure your preferred provider using the environ

## 星数曲线

```mermaid
xychart-beta
    title "synergyai-nl/svelte-langgraph 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `06c0219d969d` · [字段定义](../../DATASET.md)*
