# danger-dream/Parrot

⭐ 25 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/danger-dream/Parrot) · 个人维护 · 中文 README

**面向开发者的多家族 AI API 中转网关，TG Bot 图形化管理**

一个 AI 协议代理/中转工具：把 Claude、ChatGPT/Codex、Cursor、Qoder 等 OAuth 账号与第三方 API 统一抽象为「渠道」，对外提供 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses 等入口协议。核心机制包括评分调度（EMA 延迟+失败惩罚）、故障转移与错误阶梯冷却、会话亲和、OAuth 自动刷新与配额监控、模型别名映射，以及通过 Telegram Bot 完成渠道、API Key 与网络设置的全图形化配置。提供图片/视频生成接口转发与 MCP 服务端点。限制：编辑接口定位为单图编辑，不含多图组合。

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

- 三入口协议：Anthropic Messages / OpenAI Chat / OpenAI Responses，家族内互转
- OAuth 渠道自动刷新与配额监控（Claude usage、Codex rate-limit 头、Cursor 套餐池）
- 评分调度+故障转移+错误阶梯冷却+渠道并发限制与 FIFO 排队
- Telegram 图形面板管理渠道/OAuth/API Key/网络设置（DNS/DoT/DoH/SOCKS5）

## 适用场景

- 把多个 Claude/ChatGPT OAuth 订阅账号统一复用并统计用量
- 为 Claude Code CLI、Codex CLI 等下游客户端提供统一接入端点
- 需要渠道故障转移和自动冷却的生产环境中转服务
- 通过 TG Bot 远程管理上游渠道和模型映射

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **多家族、多渠道、故障转移的 AI 协议代理**
> L12: Parrot 的核心价值：**一个进程管住所有 AI 家族的上游复用**。你手上有一堆 Claude OAuth 账号、ChatGPT Plus OAuth 账号、Cursor 订阅账号、第三方 GLM / Codex Codin
> L20: |`POST /v1/messages`|Anthropic Messages API|Claude Code CLI、OpenClaw、任何 Anthropic SDK|

## 星数曲线

```mermaid
xychart-beta
    title "danger-dream/Parrot 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-12-19"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-20 23 → 2026-12-19 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `af555e24d9c7` · [字段定义](../../DATASET.md)*
