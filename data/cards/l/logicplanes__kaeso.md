# logicplanes/kaeso

⭐ 99 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/logicplanes/kaeso) · [官网](https://kaeso.app) · 个人维护 · 中文 README

**自托管开源 AI 网关：统一 API 接入多家模型与预算控制**

用 Rust 编写、MIT 许可（无付费版）的自托管 AI 网关：将 51 家 provider 统一为一个 API，应用保留原有 OpenAI/Anthropic/Gemini/ElevenLabs SDK 即可调用。提供硬/软预算控制、回退与重试路由、密钥池、密钥脱敏与个人数据遮蔽、SSO/SCIM 与审计日志、MCP portal、版本化评测，以及 Mac/Windows/Linux 桌面应用与 CLI。运行依赖 PostgreSQL、ClickHouse 和 Valkey（随启动脚本一并部署），可通过 Docker、多个云平台或 Kubernetes 部署。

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

- 51 家 provider 统一为一个 API，并兼容自有 vLLM/Ollama/LM Studio/llama.cpp
- 按组织/项目/成员/密钥的硬或软预算控制
- SSO、SCIM、角色与审计日志；MCP portal 供 claude.ai/ChatGPT 等客户端使用
- 安装镜像、图表与发布文件均带签名构建溯源，TLS 默认启用后量子密钥交换

## 适用场景

- 团队统一管理多家 LLM provider 的接入、密钥与预算
- 为内部应用提供带回退与重试的模型路由
- 自托管 MCP 服务器门户供各客户端接入
- 对企业内 LLM 使用做成本与日志审计

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The open-source AI gateway you run yourself
> L55: Apps keep their OpenAI, Anthropic, Gemini or ElevenLabs SDK, and Kaeso translates for each of the 51 providers and 
> L68:  MCP portal Your MCP servers for claude.ai, ChatGPT and any client

## 星数曲线

```mermaid
xychart-beta
    title "logicplanes/kaeso 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 13 --> 106
    line [20, 62, 65, 66, 68, 91, 92, 93, 98, 99]
```

2026-11-25 20 → 2026-12-19 99（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c6ebc8c1a4cc` · [字段定义](../../DATASET.md)*
