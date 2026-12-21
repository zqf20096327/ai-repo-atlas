# XuexGao/free-llm-router

⭐ 84 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/XuexGao/free-llm-router) · 个人维护 · 中文 README

**聚合 15 家供应商账号池的 OpenAI/Anthropic 兼容 LLM 网关**

部署在 Cloudflare Workers 上的 LLM 网关：把 15 家供应商的账号池聚合为 OpenAI Chat Completions、Responses 与 Anthropic Messages 三种兼容入口，按 provider/model 前缀路由，含账号池选号、失败换号、凭据自动续期、AES-GCM 加密落盘。附带管理面板（供应商/任务/用量/密钥等 7 个视图）、一键签到与成长任务自动化，以及一个 ChatGPT 式聊天应用。需 Cloudflare 账号（Free 计划）与 Node.js/wrangler 部署；不支持 previous_response_id 等有状态特性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 Provider 接口接入 15 家供应商，模型名前缀路由与 aggregate 聚合选路
- 提供 OpenAI、Responses、Anthropic Messages 三种兼容 API 与 count_tokens 本地估算
- 子密钥可限制用量、模型、来源 IP（CIDR），仅可调 /v1/*
- 凭据 AES-GCM 加密存 Durable Object SQLite，每小时 cron 过期前自动续期

## 适用场景

- 为 Claude Code / Codex CLI 等客户端提供统一的免费账号池入口
- 给团队签发受限子密钥并统计各模型用量
- 自动化完成多家供应商的签到与成长任务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: 把多个大模型供应商的账号池，聚合成**一个 OpenAI 兼容的 API**，外加任务自动化
> L14: - **OpenAI 兼容网关** —— `GET /v1/models`、`POST /v1/chat/completions`，流式与非流式，
> L26: - **15 家供应商** —— 统一 `Provider` 接口，模型名用 `provider/model` 前缀路由。

## 星数曲线

```mermaid
xychart-beta
    title "XuexGao/free-llm-router 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 80 --> 85
    line [81, 82, 83, 84, 84]
```

2026-12-10 81 → 2026-12-21 84（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `637d7aa92e1f` · [字段定义](../../DATASET.md)*
