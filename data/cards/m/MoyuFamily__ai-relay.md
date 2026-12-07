# MoyuFamily/ai-relay

⭐ 131 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/MoyuFamily/ai-relay) · [官网](https://airelay.moyuday.com) · 组织维护 · 中文 README

**自托管个人 AI API 网关：统一接入多家 LLM 并自动轮换故障切换**

轻量级个人 AI API 网关，将多个上游 LLM 提供商聚合为单一端点。内置 OpenAI/Anthropic 兼容格式转换，支持多密钥轮询、429/5xx 自动冷却、跨提供商故障切换链与熔断。提供 Cloudflare Workers、Vercel、Docker（VPS/NAS）及本地 npm CLI 四种部署方式，附带可视化管理台管理密钥池、模型别名、用量统计与 webhook 通知。MIT 许可。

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

- 单一端点接入 OpenAI、Anthropic、Gemini、DeepSeek、OpenRouter 及任何兼容上游
- OpenAI ↔ Anthropic 请求格式双向透明转换
- 多密钥轮询、429/5xx 冷却、跨提供商故障切换与熔断
- 可视化控制台：密钥池、模型别名、在线中继测试、用量分析

## 适用场景

- 为 Claude Code / Codex / Cursor 等客户端统一配置多个模型上游
- 在 Cloudflare Workers / Vercel / 自有 VPS 上自托管 API 网关
- 管理多个提供商密钥池并自动处理限流与故障切换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Lightweight personal AI API gateway — one endpoint for all your LLM providers**
> L111: - **One Endpoint for Every Model**: Built-in OpenAI, Anthropic (Claude), Google Gemini, DeepSeek, OpenRouter, and 
> L112: - **Built for Reliability**: Multi-key round-robin rotation, automatic 429/5xx cooldowns, cycle-safe cross-provide

## 星数曲线

```mermaid
xychart-beta
    title "MoyuFamily/ai-relay 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-21", "2026-12-07"]
    y-axis "stars" 129 --> 134
    line [130, 132, 133, 132, 131, 131]
```

2026-11-07 130 → 2026-12-07 131（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `de92f1d00bac` · [字段定义](../../DATASET.md)*
