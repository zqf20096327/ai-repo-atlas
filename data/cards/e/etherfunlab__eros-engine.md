# etherfunlab/eros-engine

⭐ 81 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 个人维护 · 中文 README

**面向 AI 陪伴产品的 Rust 有状态引擎：持久记忆与关系状态**

用 Rust 编写的 AI 陪伴引擎，分四个 crate（core/llm/store/HTTP server）：核心是双层记忆（共享层+每段关系私有层）、六维好感度模型（随交互变化并随时间衰减）、人格决策引擎（规则与掷骰决定回应方式，可选 LLM judge），并支持最多 64 人格的群聊、约会活动、语音打断通道、世界模拟等。以 HTTP API 形式运行（SSE 流式），可经 cargo add 嵌入其他 Rust 服务，或用 GHCR Docker 镜像部署；需 Postgres 16+ 与 pgvector。官方 Web 客户端闭源，需自带 UI。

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

- 双层记忆：共享层 + 每段关系私有层，跨会话持久
- 六维好感度模型：分级写入、时间衰减、影响语气与是否回复
- 人格决策引擎（PDE）+ 可选 LLM judge，生成前决定回合走向
- 完整聊天路径：SSE 流式、图像理解/生成、按任务选模、多 provider 路由

## 适用场景

- 为陪伴/角色聊天类产品提供有状态后端核心
- 构建需要长期记忆与关系演进的角色应用
- 多人格群聊与世界模拟等场景的后端引擎

## 场景标签

`Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source Rust engine for AI companions that feel real: persistent memory, an evolving relationship model, an
> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-30"]
    y-axis "stars" 77 --> 82
    line [79, 78, 79, 80, 81, 81]
```

2026-12-01 79 → 2026-12-30 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `02f8d7726e8e` · [字段定义](../../DATASET.md)*
