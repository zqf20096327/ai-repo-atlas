# varium-ai/bosapi

⭐ 109 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/varium-ai/bosapi) · [官网](https://bosapi.net/) · 组织维护 · 中文 README

**自托管 AI 网关：托管上游密钥、下发团队配额密钥并脱敏**

Go + React 编写的自托管 AI 网关，面向工程团队与编码 agent：在自有服务器保管上游 API 密钥与官方订阅 OAuth 会话，签发按团队隔离、带 QPS 限额与滚动预算的网关密钥，并在内存中对提示中的凭据类内容脱敏后转发。支持 OpenAI Chat Completions、Responses、Anthropic Messages、Gemini 四种接口。MIT 社区版限 2 个组织、10 个网关密钥，0% 加价；商业能力（自动路由、专有检测器等）不在源码树内。通过 Docker Compose 从源码构建部署，依赖 MySQL 8.4 与 Redis 7.4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保管上游密钥与官方订阅 OAuth 会话，签发带 QPS/滚动配额的团队密钥
- 内存中凭据脱敏与 Request ID 审计证据（7 天过期、不存原始提示）
- 多协议路由：OpenAI Chat Completions / Responses、Anthropic Messages、Gemini
- MFA、RBAC、组织隔离与 5 语言本地化控制台

## 适用场景

- 为团队的 Claude Code / Codex / Cursor 统一配发受控 API 密钥
- 防止未撤销的主密钥泄露或重试循环耗尽月度预算
- 追溯哪个工具消耗了多少 token 并留存安全事件审计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The open-source, self-hosted AI gateway for engineering teams and coding agents.
> L38: - **Built for AI coding agents & multi-protocol routing** — Connect **Claude Code, Codex, Cursor, Cline, Gemini CLI
> L165: The MIT-licensed **BOS API Community Edition** is **free forever with 0% token markup**—purpose-built for individu

## 星数曲线

```mermaid
xychart-beta
    title "varium-ai/bosapi 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-27", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 119
    line [3, 4, 5, 32, 87, 96, 55, 105, 107, 109]
```

2026-11-18 3 → 2026-12-19 109（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `f3da58f8a9c0` · [字段定义](../../DATASET.md)*
