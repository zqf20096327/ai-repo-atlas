# etherfunlab/eros-engine

⭐ 78 · Rust · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护 · 中文 README

**给开发者的 AI 陪伴引擎：持久记忆与关系状态管理**

用 Rust 编写的 AI 陪伴引擎，以四个 crate 分离领域逻辑、模型访问、持久化与 HTTP 服务：两层记忆（用户事实+关系故事）、六维亲密度随交互变化并衰减、生成前的 Persona 决策引擎、结构化用户画像，以及含 SSE 流式、图像理解、语音打断（barge-in）、群聊、约会、模拟世界的完整对话路径。以库形式嵌入 Rust 服务，或以 Docker 运行 API 服务器；依赖 Postgres 16+ 与 pgvector，官方 Web 客户端闭源，需自带 UI。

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

- 两层记忆：用户事实账本与关系故事（arc/episodes/journal）
- 六维亲密度模型：分级写入、时间衰减，可影响是否回复
- SSE 流式聊天、语音 turn 通道与打断（barge-in）处理
- 可嵌入库（crates.io）或 Docker 部署 API 服务器

## 适用场景

- 为陪伴/角色聊天类产品提供有状态的对话与记忆后端
- 构建需要关系状态随时间演变的日记、教练、导师类应用
- 自托管 AI 陪伴服务并通过 BYOK 让用户自带模型密钥

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source Rust engine for AI companions that feel real: persistent memory, an evolving relationship model, an
> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-12-03", "2026-12-06"]
    y-axis "stars" 65 --> 80
    line [66, 77, 78, 79, 78, 78]
```

2026-11-06 66 → 2026-12-06 78（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f8ef802e04cd` · [字段定义](../../DATASET.md)*
