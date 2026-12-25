# eyalshub/CommonsAI

⭐ 4 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/eyalshub/CommonsAI) · 个人维护

**给 LLM 应用提供本地网关：记忆、记录、计价与路由每次调用**

运行在本机的本地网关，位于聊天 UI/Agent 与模型服务商之间：通过把记忆写入最新用户消息（不改 system）保持服务商 prompt cache 不失效；以 SQLite+JSONL 记录每次请求的 token、成本、延迟与工具调用，密钥脱敏，支持日上限与按客户端预算；commons-auto 按对话选模型并在 429/5xx 时回退。仅回环监听，需 Node.js ≥22.18，支持 Docker 方式运行。README 自述缓存保证仅为测试而非公开基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记忆注入最新消息以保持 provider prompt cache（自述 86% cache-read share）
- 每次调用记录与计价：SQLite+JSONL、密钥脱敏、日上限与预算
- commons-auto 按对话选模型，429/5xx 回退并自评结果
- Anthropic↔OpenAI 格式互译，Claude Code 可接任意 OpenAI 兼容模型

## 适用场景

- 给 Claude Code 或 OpenAI 兼容客户端统一加本地记忆与调用记录
- 在本地追踪多模型对话的成本与路由
- 用自有 API key 在本机代理所有模型调用而不上传数据

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Cache-aware memory for LLM apps, in a local gateway on your own keys.
> L24: Commons runs on your machine, between your chat UIs and agents and the model providers you pay. Every request passe

## 星数曲线

```mermaid
xychart-beta
    title "eyalshub/CommonsAI 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-25 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d7dde220ac56` · [字段定义](../../DATASET.md)*
