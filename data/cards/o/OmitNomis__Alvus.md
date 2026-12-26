# OmitNomis/Alvus

⭐ 21 · Go · MIT · 推送 2026-11-20 · [GitHub](https://github.com/OmitNomis/Alvus) · 个人维护

**给 AI agent 轮换免费档 API key、吸收 429 限流的 Go 代理**

单二进制 Go 代理，置于 agent/IDE 与上游 API 之间，通过 key 池轮换、每 key 冷却与限速、静默重试吸收 429/502/503 错误，并支持 SSE 流式透传与 Retry-After 头处理。被拒 key 进入隔离并按指数退避重探。内置健康端点、离线仪表盘与动态配置编辑；默认绑定 127.0.0.1，LAN 暴露需 admin token。提供 Claude Code 模式做 Anthropic Messages API ⇄ OpenAI 双向翻译，另有 TTS 桥接。MIT 许可，依赖纯 Go 标准库。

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

- key 池 round-robin 分发、冷却、隔离重探与可配置 RPM_LIMIT 主动限速
- Anthropic Messages API ⇄ OpenAI 双向翻译（Claude Code 模式）
- 零依赖静态二进制（约 5 MB，空闲内存约 2 MB），支持 linux/amd64/arm64/arm/386
- 离线仪表盘与健康端点，支持 .env 热重载

## 适用场景

- 聚合多个免费档 key 提升 agent 会话的有效 RPM
- 让 OpenAI 兼容的 agent/IDE 接入不同上游而不中断
- 在低配硬件（如树莓派 Zero）上长期运行代理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4: > A lightweight Go proxy that silently absorbs rate limit errors and keeps your AI agent running.
> L28: Alvus sits between your agent and the upstream API. You give it a pool of keys. It handles everything else — round-

## 星数曲线

```mermaid
xychart-beta
    title "OmitNomis/Alvus 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 20 --> 23
    line [22, 21, 21]
```

2026-11-27 22 → 2026-12-26 21（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2cf80ef1ca25` · [字段定义](../../DATASET.md)*
