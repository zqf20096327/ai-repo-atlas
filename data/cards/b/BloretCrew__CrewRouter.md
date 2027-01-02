# BloretCrew/CrewRouter

⭐ 37 · JavaScript · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/BloretCrew/CrewRouter) · [官网](https://crewrouter.bloret.net) · 组织维护 · 中文 README

**面向团队的 AI 模型 API 网关：统一接入并转发多种上游提供商**

自托管的 AI 模型 API 网关，接受 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini generateContent/Interactions 格式请求并转发到配置的上游提供商，支持按实例配置模型别名与路由规则。设计上提供商配置与用户访问分离，用户可调用模型但无法管理提供商。提供 Docker Compose、GitHub Releases 发布包与源码三种部署方式，含 cr CLI/TUI 与 beta 版 Node/TypeScript SDK。分 personal 与 team 两个版本，初始化后不可切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接受 OpenAI/Anthropic/Gemini 四种 API 协议请求并转发上游
- 提供商配置与用户访问分离，服务端强制访问检查
- 按实例配置模型别名与路由规则
- 提供 cr CLI/TUI 与 npm 上的 beta SDK

## 适用场景

- 团队统一管理 AI 模型接入与 API Key 分发
- 让 Claude Code、Cursor 等客户端指向自建网关调用模型
- 个人自托管部署统一管理多个上游提供商

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4:  A self-hosted API gateway for AI models
> L16: CrewRouter is an AI model gateway built for teams. Provider configuration is separate from user access: users can c
> L18: CrewRouter accepts OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and Gemini `generateContent` and 

## 星数曲线

```mermaid
xychart-beta
    title "BloretCrew/CrewRouter 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 34 --> 38
    line [35, 36, 37, 37]
```

2026-12-04 35 → 2027-01-02 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0185c3cfddb1` · [字段定义](../../DATASET.md)*
