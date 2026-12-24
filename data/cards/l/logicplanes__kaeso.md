# logicplanes/kaeso

⭐ 107 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/logicplanes/kaeso) · [官网](https://kaeso.app) · 个人维护 · 中文 README

**自托管 AI 网关：统一 API 接入多家模型并管控预算路由**

用 Rust 编写的开源自托管 AI 网关，MIT 许可且无付费版。将 OpenAI、Anthropic、Gemini 等 51 家提供商与本地运行时统一到一个 API，应用保留原有 SDK 即可接入；提供硬/软预算控制、fallback 与重试路由、密钥池、数据脱敏 guardrails、日志与成本统计、SSO/SCIM 与审计日志、MCP portal、版本化 evals。通过安装脚本部署，依赖 PostgreSQL、ClickHouse 与 Valkey，支持 Docker、Kubernetes 及多家云平台一键部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 51 家提供商统一到一个 API，并转译各家 SDK 请求
- 按组织/项目/成员/密钥设置硬或软预算
- fallback、重试、加权分流与密钥池路由
- MCP portal 面向 claude.ai、ChatGPT 等客户端暴露 MCP 服务器

## 适用场景

- 企业内自托管统一 LLM 接入点并控制各团队预算
- 为应用配置多提供商 fallback 与密钥池
- 在网关层屏蔽密钥与个人数据后再转发请求
- 通过 MCP portal 向 claude.ai、ChatGPT 提供内部 MCP 服务器

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The open-source AI gateway you run yourself
> L55: Apps keep their OpenAI, Anthropic, Gemini or ElevenLabs SDK, and Kaeso translates for each of the 51 providers and 
> L61:  Routes Fallbacks, retries, weighted splits and key pools

## 星数曲线

```mermaid
xychart-beta
    title "logicplanes/kaeso 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 12 --> 115
    line [20, 62, 65, 66, 68, 91, 92, 93, 98, 99, 100, 102, 106, 107]
```

2026-11-25 20 → 2026-12-24 107（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `62492f02cbab` · [字段定义](../../DATASET.md)*
