# XuexGao/free-llm-router

⭐ 82 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/XuexGao/free-llm-router) · 个人维护 · 中文 README

**把 15 家大模型账号池聚合为一个 OpenAI/Anthropic 兼容 API 网关**

部署在 Cloudflare Workers（Free 计划即可）的 LLM 网关：聚合 15 家供应商账号池，提供 OpenAI Chat/Responses 与 Anthropic Messages 兼容端点，含流式、工具调用、聚合路由与失败换号；凭据 AES-GCM 加密存 Durable Object，带自动续期、签到与成长任务自动化、子密钥限额（请求数/Token/IP/模型）与用量统计；附带 ChatGPT 式聊天应用与管理面板。需 Node.js 与 Cloudflare 账号，npm 安装后 wrangler 部署。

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

- OpenAI 兼容网关与 Anthropic Messages API（含 count_tokens），给 Claude Code / Codex CLI 等客户端接入
- 15 家供应商账号池，聚合路由按积分到期顺序选渠道，失败自动换号
- 凭据 AES-GCM 加密存 Durable Object SQLite，12 家支持自动续期
- 子密钥可限请求数、Token、来源 IP 与可用模型，只能调 /v1/*

## 适用场景

- 把多家供应商账号聚合成一个 API 基址给本地 CLI 客户端用
- 给团队成员签发带用量与模型限制的子密钥
- 在 Cloudflare Workers 免费计划上自托管 LLM 网关与聊天界面
- 自动完成各供应商的签到与成长任务

## 场景标签

`模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3: 把多个大模型供应商的账号池，聚合成**一个 OpenAI 兼容的 API**，外加任务自动化
> L14: - **OpenAI 兼容网关** —— `GET /v1/models`、`POST /v1/chat/completions`，流式与非流式，
> L26: - **15 家供应商** —— 统一 `Provider` 接口，模型名用 `provider/model` 前缀路由。

## 星数曲线

```mermaid
xychart-beta
    title "XuexGao/free-llm-router 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 80 --> 83
    line [81, 82, 82]
```

2026-12-10 81 → 2026-12-18 82（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6a16d2b46157` · [字段定义](../../DATASET.md)*
