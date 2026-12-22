# logicplanes/kaeso

⭐ 102 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/logicplanes/kaeso) · [官网](https://kaeso.app) · 组织维护

**自托管 AI 网关：统一 API 接入多家模型与本地运行时**

Rust 编写的开源自托管 AI 网关，MIT 许可、无付费版。在 51 个提供商之后提供统一 API，应用保留原有 OpenAI/Anthropic/Gemini/ElevenLabs SDK，由网关做协议转换。内置硬预算控制、回退与重试、密钥池、SSO/SCIM、护栏（掩码密钥与个人数据）、日志计费、评测（版本化提示词与数据集）及 MCP portal。依赖 PostgreSQL、ClickHouse、Valkey，通过安装脚本或 Docker 在 Linux 服务器部署，也提供各云平台一键部署与 Kubernetes/Helm。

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

- 51 个提供商统一 API，兼容 OpenAI/Anthropic/Gemini/ElevenLabs SDK
- 预算控制、回退/重试/加权分流与密钥池
- SSO、SCIM、角色与审计日志
- MCP portal 与评测（版本化提示词、数据集、评分）

## 适用场景

- 为团队统一管理多个模型提供商的 API 密钥与调用
- 按组织/项目/成员设置模型调用预算
- 自托管网关接入 vLLM、Ollama 等本地模型
- 为 claude.ai、ChatGPT 等客户端托管 MCP 服务器

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The open-source AI gateway you run yourself
> L55: Apps keep their OpenAI, Anthropic, Gemini or ElevenLabs SDK, and Kaeso translates for each of the 51 providers and 
> L61:  Routes Fallbacks, retries, weighted splits and key pools

## 星数曲线

```mermaid
xychart-beta
    title "logicplanes/kaeso 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 12 --> 110
    line [20, 62, 65, 66, 68, 91, 92, 93, 98, 99, 100, 102]
```

2026-11-25 20 → 2026-12-22 102（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `38332ce6144a` · [字段定义](../../DATASET.md)*
