# logicplanes/kaeso

⭐ 107 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/logicplanes/kaeso) · [官网](https://kaeso.app) · 个人维护 · 中文 README

**自托管 AI 网关：统一 API 接入多家模型并控制预算路由**

用 Rust 编写的开源（MIT，无付费版）自托管 AI 网关：应用保留现有 OpenAI/Anthropic/Gemini/ElevenLabs SDK，由网关翻译转发至 52 个 provider 及本地 vLLM/Ollama/LM Studio/llama.cpp。控制面提供路由与故障转移、按组织/项目/成员/密钥的硬预算、脱敏 guardrails、请求日志、SSO/SCIM 与审计、MCP portal、版本化 evals。默认依赖 PostgreSQL、ClickHouse 与 Valkey，提供一键安装脚本、`kaeso up` 本地启动及 Render/AWS/Kubernetes 等多平台部署。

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

- 52 个 provider 统一为一个 API，兼容各家 SDK 的自动翻译
- 硬/软预算控制与 key 池、fallback、加权分流
- SSO、SCIM、角色与审计日志；MCP portal 供 claude.ai/ChatGPT 等客户端使用
- 版本化 prompts、数据集与评分的 evals 功能

## 适用场景

- 为团队自托管一个统一入口管理多家模型 API 密钥与用量预算
- 应用不改代码即可切换或 fallback 到其他模型 provider
- 接入本地 vLLM/Ollama 等模型并与云端模型共用一套路由
- 为 claude.ai、ChatGPT 等客户端托管 MCP 服务器门户

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The open-source AI gateway you run yourself
> L57: Apps keep their OpenAI, Anthropic, Gemini or ElevenLabs SDK, and Kaeso translates for each of the 52 providers and 
> L63:  Routes Fallbacks, retries, weighted splits and key pools

## 星数曲线

```mermaid
xychart-beta
    title "logicplanes/kaeso 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 58 --> 111
    line [62, 65, 66, 68, 91, 92, 93, 98, 99, 100, 102, 106, 107, 107]
```

2026-11-26 62 → 2026-12-25 107（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6ad62597ce6c` · [字段定义](../../DATASET.md)*
