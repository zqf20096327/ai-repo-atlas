# BloretCrew/CrewRouter

⭐ 35 · JavaScript · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/BloretCrew/CrewRouter) · [官网](https://crewrouter.bloret.net) · 组织维护 · 中文 README

**团队级 AI 模型统一网关：一个端点接入多家模型供应商**

CrewRouter 是可自托管的 AI 模型网关，把 OpenAI、Anthropic、Gemini、DeepSeek 等上游供应商聚合为一个 OpenAI / Anthropic / Gemini 兼容端点，团队成员使用网关下发的 Key 调用，供应商密钥保留在网关内。提供协议自动转换、按团队路由、Fusion 多模型并发裁判、用量统计与计费、Key 管理与代理池。支持 Personal / Team 两种 Edition（初始化后固定）。通过一键包、Docker 或 Node.js 源码部署，依赖 PostgreSQL ≥ 14，并提供 Desktop 安装包、npm 发布的 TypeScript SDK 与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 聚合多供应商为一个 OpenAI / Anthropic / Gemini 兼容端点，只需改 base_url
- 协议双向自动转换：Gemini 客户端可调其它上游，OpenAI/Anthropic 客户端可调 Gemini 上游
- Fusion 模式并发多模型并由裁判模型综合回答
- 团队权限、限额计费、Key 调度与插件商店

## 适用场景

- 为团队统一发放模型访问 Key，隐藏供应商密钥
- 让 Claude Code、Cursor 等客户端只改 base_url 即可接入多供应商
- 统计各模型、Key、时间的请求量、Token 与成本
- 通过代理池与密钥轮换管理跨境上游访问

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  一个 API 端点，接入所有 AI 模型。
> L37: CrewRouter 把多家上游模型供应商收成 **一个 OpenAI / Anthropic / Gemini 兼容端点**。团队成员只拿网关下发的 Key，用 Claude Code、Codex、Cursor、OpenCode
> L43: - [x] **多供应商聚合** — OpenAI、Anthropic、Gemini、DeepSeek 等，一个端点全部接入

## 星数曲线

```mermaid
xychart-beta
    title "BloretCrew/CrewRouter 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-13 35 → 2026-12-12 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `fb293d93afe3` · [字段定义](../../DATASET.md)*
