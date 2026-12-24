# allswebtech/trouteai

⭐ 28 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/allswebtech/trouteai) · [官网](https://www.allsweb.com/trouteai) · 个人维护

**自托管 AI 网关：一个兼容 OpenAI/Anthropic 的 API 接入多提供商**

以 npm 包分发的自托管 LLM 网关与路由器（MIT 许可，基于 Node.js 与 SQLite）：在 Web 仪表盘中添加提供商账户并创建 API 密钥后，任何 OpenAI 或 Anthropic 兼容应用指向同一 base URL 即可调用。内置 290+ 提供商接入，支持 combo 多模型回退（顺序、轮询、加权、成本优化等路由策略），针对编码代理做了 Claude Code 模型发现、thinking 设置透传与上下文超限错误改写。凭证静态加密，无遥测，默认仅向用户添加的提供商发送数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个端口同时提供 OpenAI（/v1/chat/completions 等）与 Anthropic（/v1/messages）格式
- 290+ 提供商经 API key 或账户登录接入，另有 combo 多模型回退与 17 种路由策略
- 用量限额（5 小时/周/日）用尽后自动跳过账户，重置后恢复使用
- 针对 Claude Code：模型发现、thinking 透传、上下文超限错误按可恢复措辞返回

## 适用场景

- 给 Claude Code / Codex CLI 统一配置多个模型提供商并自动回退
- 在家用或服务器上自托管管理自己的 AI 提供商账户与密钥
- 按应用分配独立 API key 并在仪表盘中查看用量与日志
- 聚合各家免费额度并按限额顺序切换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Free, self-hosted AI gateway: one OpenAI- and Anthropic-compatible API for Claude Code, Codex and your apps, with f
> L49: **Your AI. Your Models. Your Rules.** TRouteAI is a free, open-source (MIT), self-hosted AI
> L52: Anthropic SDKs, and other tools. A **combo** is one model name that tries several provider models

## 星数曲线

```mermaid
xychart-beta
    title "allswebtech/trouteai 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-12", "2026-12-24"]
    y-axis "stars" 27 --> 37
    line [36, 29, 28, 28]
```

2026-11-26 36 → 2026-12-24 28（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3f24ca8a3254` · [字段定义](../../DATASET.md)*
