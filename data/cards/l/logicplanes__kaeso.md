# logicplanes/kaeso

⭐ 118 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/logicplanes/kaeso) · [官网](https://kaeso.app) · 个人维护

**自托管的 AI 网关：统一 API 接入多家模型并做预算与路由管控**

用 Rust 编写的开源 AI 网关，将 52 个模型提供方与本地运行时整合到单一 API 后端；应用保留原有 OpenAI、Anthropic、Gemini 或 ElevenLabs SDK，由 Kaeso 做协议转换。控制面提供回退与重试路由、按组织/项目/成员/密钥的硬软预算、敏感信息屏蔽、成本日志、SSO 与 SCIM、MCP 门户以及版本化评测。通过安装脚本或 Docker 在 Linux 服务器启动，依赖 PostgreSQL、ClickHouse 与 Valkey，也可部署到各云平台与 Kubernetes。MIT 许可，无付费版本。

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

- 52 个 provider 经协议转换接入统一 API，兼容各家官方 SDK
- 硬/软预算按组织、项目、成员或密钥分级控制
- 回退、重试、加权分流与密钥池路由
- MCP 门户向 claude.ai、ChatGPT 等客户端暴露自建 MCP 服务器

## 适用场景

- 为团队统一管理多个模型 API 密钥与预算
- 在同一后端下切换云端与本地模型并配置故障回退
- 给内部应用提供带日志与成本核算的 LLM 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The open-source AI gateway you run yourself
> L57: Apps keep their OpenAI, Anthropic, Gemini or ElevenLabs SDK, and Kaeso translates for each of the 52 providers and 

## 星数曲线

```mermaid
xychart-beta
    title "logicplanes/kaeso 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 57 --> 123
    line [62, 65, 66, 68, 91, 92, 93, 98, 99, 100, 102, 106, 107, 108, 118]
```

2026-12-01 62 → 2026-12-31 118（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `34ab53bd88bc` · [字段定义](../../DATASET.md)*
