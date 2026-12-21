# etherfunlab/eros-engine

⭐ 80 · Rust · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护

**面向 AI 陪伴产品的 Rust 状态核心：持久记忆与关系模型**

以四个 crate（core/store/llm/server）划分领域逻辑、模型访问、持久化与 HTTP 服务，可作为 API 运行或嵌入下游 Rust 服务。核心机制包括双层记忆、六维好感度（带衰减与分级写入）、生成前决策引擎、结构化用户画像账本、带打断处理的语音通道、模拟世界与群聊导演。限制：官方 Eros Chat 网页客户端闭源，需自备 UI；Postgres 16+ 与 pgvector 为部署前置；非通用 agent 框架，匹配与商城等功能明确列为非目标。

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

- 两层记忆、六维好感度模型与生成前 Persona 决策引擎
- 完整聊天路径：SSE 流式、图像理解/生成、BYOK/BYOC、调用审计
- 最多 1 用户 + 7 人格的群聊导演与发言接力
- 可选世界模拟与生活事件系统，未配置时零查询零后台任务

## 适用场景

- 为陪伴/日记/教练/导师类产品提供有状态后端核心
- 自建 Rust 服务时以库形式嵌入记忆与关系管线
- 运营多人格群聊或模拟世界类社交体验（非商城/匹配部分）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source Rust engine for AI companions that feel real: persistent memory, an evolving relationship model, an
> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-10", "2026-12-19", "2026-12-21"]
    y-axis "stars" 77 --> 81
    line [79, 78, 79, 80, 80]
```

2026-11-22 79 → 2026-12-21 80（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `74c191d746f3` · [字段定义](../../DATASET.md)*
