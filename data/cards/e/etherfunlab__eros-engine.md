# etherfunlab/eros-engine

⭐ 81 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护 · 中文 README

**AI 伴侣应用的 Rust 有状态引擎：记忆、关系与人格决策**

Rust 编写的 AI 伴侣引擎，分为 core/store/llm 三个库 crate 和一个以 Docker 镜像分发的 HTTP 服务。核心机制包括：共享+私有双层记忆、六维好感度衰减模型、生成前的规则决策引擎（PDE，可选 LLM judge）、模拟世界日程、最多 64 人格的群聊、带打断的语音通道。聊天路径默认走 OpenRouter，可通过 [providers] 配置 OpenAI 兼容端点与嵌入路由。持久化依赖 Postgres 16+ 与 pgvector，认证默认使用 Supabase JWT。Non-goals 声明其不含匹配与社交产品层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双层记忆（共享层+每段关系私有层，含周年回顾）
- 六维好感度模型：分级写入、随时间衰减并影响回复行为
- Persona Decision Engine 在生成前决定人格的回合行为，LLM judge 为可选项
- SSE 流式聊天与语音打断（barge-in）双通道，群聊最多 64 人格

## 适用场景

- 为 AI 伴侣/角色聊天产品提供跨会话记忆与关系状态后端
- 搭建会随互动改变态度的教练、导师或日志类应用
- 需要 BYOK/BYOC：让终端用户自带端点或托管不落盘的角色卡

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source Rust engine for AI companions that feel real: persistent memory, an evolving relationship model, an
> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-19", "2026-12-22", "2027-01-02"]
    y-axis "stars" 77 --> 82
    line [78, 79, 80, 81, 81]
```

2026-12-04 78 → 2027-01-02 81（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d24c4a88641f` · [字段定义](../../DATASET.md)*
