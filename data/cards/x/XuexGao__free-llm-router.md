# XuexGao/free-llm-router

⭐ 89 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/XuexGao/free-llm-router) · 个人维护 · 中文 README

**把15家供应商账号池聚合成OpenAI/Anthropic兼容网关**

部署在 Cloudflare Workers（Free 计划可用）上的 LLM 网关：将 15 家供应商的账号统一为账号池，对外暴露 OpenAI 兼容接口、Responses API 与 Anthropic Messages API，按 provider/model 前缀路由，aggregate 通道按积分最快作废选渠道、失败自动换号。内置 ChatGPT 式聊天应用、子 API Key（限额/IP/模型白名单）、凭据 AES-GCM 加密存储与自动续期，以及供应商签到与成长任务自动化。限制：Responses API 不支持 previous_response_id 与 store，count_tokens 为保守估值。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 15 家供应商账号池，统一 OpenAI / Anthropic / Responses 三类接口
- aggregate 路由按积分最快作废选渠道，失败自动换号
- 子 API Key 支持用量、IP（CIDR）、模型白名单与过期时间限制
- 凭据 AES-GCM 加密存于 Durable Object SQLite，支持自动续期与签到任务自动化

## 适用场景

- 把 Claude Code / Codex CLI 等客户端接到一个统一入口复用多个免费账号
- 签发受限子密钥给团队或外部客户端并统计用量
- 托管一个带多会话与工具调用的自用聊天应用
- 自动完成各家供应商的签到与成长任务

## 场景标签

`模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3:  多家大模型供应商的账号池，聚合成一个 OpenAI / Anthropic 兼容入口
> L21: - **OpenAI 兼容网关** —— `GET /v1/models`、`POST /v1/chat/completions`，流式与非流式，
> L33: - **15 家供应商** —— 统一 `Provider` 接口，模型名用 `provider/model` 前缀路由。

## 星数曲线

```mermaid
xychart-beta
    title "XuexGao/free-llm-router 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 80 --> 90
    line [81, 82, 83, 84, 85, 86, 87, 86, 88, 89, 89]
```

2026-12-10 81 → 2027-01-02 89（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e44490cc33a6` · [字段定义](../../DATASET.md)*
