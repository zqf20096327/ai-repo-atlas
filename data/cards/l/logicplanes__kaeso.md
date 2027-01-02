# logicplanes/kaeso

⭐ 118 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/logicplanes/kaeso) · [官网](https://kaeso.app) · 个人维护 · 中文 README

**自托管 Rust AI 网关：统一 API 接入 53 家模型提供商并控制成本路由**

Kaeso 是一个用 Rust 编写、MIT 许可的开源自托管 AI 网关。它把 OpenAI、Anthropic、Gemini 等 53 个提供商及 vLLM、Ollama 等本地模型统一到一个 API，应用保留原有 SDK 只需改地址。关键机制包括：按条件与份额的路由、提供商失败时自动切换、按组织/项目/成员/密钥的硬预算与限流、密钥掩码等 guardrails、MCP portal、SSO/SCIM 与审计日志，以及提示词/数据集/评测管理。运行依赖 PostgreSQL、ClickHouse 与 Valkey。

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

- 53 个提供商与本地模型（vLLM/Ollama/LM Studio/llama.cpp）统一为一个 API
- 路由：按条件、按份额分配请求，提供商失败时切换
- 按组织/项目/成员/密钥的预算与限流、guardrails、MCP portal、SSO/SCIM
- MIT 许可，无付费版本；提供 Docker、桌面应用与多平台一键部署

## 适用场景

- 为多个应用统一接入多家模型提供商并集中管理密钥
- 按项目或成员设置模型预算与速率限制
- 配置路由在主模型不可用时自动切换到备用模型
- 用 MCP portal 向 claude.ai、ChatGPT 等客户端提供自有 MCP 服务器

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The open-source AI gateway you run yourself
> L71: Kaeso translates for each of the 53 providers and for your own models on vLLM, Ollama, LM Studio or llama.cpp.
> L106: - **Budgets and rate limits**, hard or soft, per organization, project, member or key

## 星数曲线

```mermaid
xychart-beta
    title "logicplanes/kaeso 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 57 --> 123
    line [62, 65, 66, 68, 91, 92, 93, 98, 99, 100, 102, 106, 107, 108, 118, 117, 117]
```

2026-12-03 62 → 2027-01-02 117（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b1f5d90322ed` · [字段定义](../../DATASET.md)*
