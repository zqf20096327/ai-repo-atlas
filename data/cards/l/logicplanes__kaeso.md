# logicplanes/kaeso

⭐ 106 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/logicplanes/kaeso) · [官网](https://kaeso.app) · 个人维护 · 中文 README

**自托管 AI 网关：一套 API 接入 51 家模型提供方**

用 Rust 编写的开源自托管 AI 网关，MIT 许可且无可付费版本。应用保留原有 OpenAI/Anthropic/Gemini/ElevenLabs SDK，由网关翻译请求到 51 家提供方及本地运行时。提供路由回退、重试、密钥池、按组织/项目/成员/密钥的硬软预算、数据脱敏护栏、成本日志、SSO/SCIM/审计、MCP portal 和版本化 evals。依赖 PostgreSQL、ClickHouse 与 Valkey，通过安装脚本在 Linux/Docker 部署，并支持 Kubernetes 及多平台一键部署。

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

- 51 个提供方走同一 API，保留各家 SDK 由网关翻译
- 硬/软预算控制，按组织、项目、成员或密钥划分
- MCP portal 为 claude.ai、ChatGPT 等客户端托管 MCP 服务器
- 发布文件带签名构建来源，TLS 优先后量子密钥交换

## 适用场景

- 给团队统一管理多家 LLM 密钥、预算与回退路由
- 自托管网关接入本地 vLLM/Ollama 模型
- 为 claude.ai 和 ChatGPT 提供自托管 MCP 服务器入口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The open-source AI gateway you run yourself
> L55: Apps keep their OpenAI, Anthropic, Gemini or ElevenLabs SDK, and Kaeso translates for each of the 51 providers and 
> L61:  Routes Fallbacks, retries, weighted splits and key pools

## 星数曲线

```mermaid
xychart-beta
    title "logicplanes/kaeso 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 12 --> 114
    line [20, 62, 65, 66, 68, 91, 92, 93, 98, 99, 100, 102, 106]
```

2026-11-25 20 → 2026-12-23 106（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3cbf06c842bc` · [字段定义](../../DATASET.md)*
