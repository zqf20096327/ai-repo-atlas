# Zyling-ai/ZyHive

⭐ 19 · Go · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/Zyling-ai/ZyHive) · [官网](https://zyling.ai) · 个人维护 · 中文 README

**自托管 AI 团队操作系统，可视化管理多智能体团队**

以 Go + Vue 3 构建的自托管平台，把 AI Agent 组织为具备身份、记忆、工具、工作区和协作关系的成员，面向个人、小团队与单机自托管部署（非多租户 SaaS）。提供流式对话与斜杠指令交互、内置 DeepSeek/通义千问/GLM 等国产模型引擎与自动故障转移、企业微信/钉钉/飞书接入、零代码 HTTP 业务连接器与双向 MCP、OpenAI 兼容网关、基于 SQLite 的持久化运行引擎与岗位权限/审批/审计治理。能力依赖相应模型凭据或服务地址。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生支持 DeepSeek、通义千问、GLM、Ollama/vLLM 等，含主备模型自动故障转移
- 提供 OpenAI 兼容网关与 Webhook，让 ERP/CRM/OA 零改造接入数字员工
- 原生接入企业微信、钉钉、飞书、Telegram 与网页客服
- 零 CGO 纯 Go SQLite 持久化 Run/Step/Checkpoint，支持重启恢复与审计

## 适用场景

- 为小团队搭建自托管的多智能体协作平台
- 把 AI 数字员工接入企业微信/钉钉/飞书办公渠道
- 让现有 ERP/CRM/OA 系统通过 OpenAI 兼容网关调用 AI
- 按岗位权限分级治理 AI 成员的工具使用与高风险审批

## 场景标签

`多智能体` `Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > 自托管的 AI 团队操作系统：以团队为核心，把 AI Agent 组织为有身份、记忆、工具、工作区和协作关系的成员。
> L28: - **国产合规与前沿多模型引擎 + 自动容灾**：原生支持 DeepSeek、阿里通义千问、火山方舟（豆包）、智谱 GLM、Kimi、MiniMax、硅基流动与企业内网 Ollama/vLLM，以及 Anthropic、Open

## 星数曲线

```mermaid
xychart-beta
    title "Zyling-ai/ZyHive 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-23 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `309e94ce6647` · [字段定义](../../DATASET.md)*
