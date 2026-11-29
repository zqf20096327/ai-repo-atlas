# etherfunlab/eros-engine

⭐ 79 · Rust · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护 · 中文 README

**Rust 编写的 AI 伴侣有状态核心引擎：记忆与关系建模**

面向构建 AI 伴侣产品的开发者，提供对话、记忆与关系状态的核心引擎：两层记忆、六维亲密度衰减模型、Persona 决策引擎、结构化用户画像、SSE 流式聊天与语音打断通道、群聊与世界模拟。以三个 crates.io 库加 Docker 发布的 HTTP 服务形式提供，需 Postgres 16+（pgvector）、OpenRouter API key 与认证源；官方 Web 客户端闭源，UI 需自备。许可证为 AGPL-3.0，提供商业授权联系方式。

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

- 两层记忆与纪念日回访的关系故事存储
- 六维亲密度随时间衰减并影响回复决策
- SSE 流式聊天、语音打断通道与群聊（1 用户+3 persona）
- OpenRouter 默认，可配置 OpenAI 兼容 providers 与 BYOK/BYOC

## 适用场景

- 为伴侣/角色聊天类产品提供持久记忆与关系状态后端
- 构建日记、教练、导师类长期陪伴应用
- 嵌入自有 Rust 服务复用亲密度与画像流水线

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a
> L96: You need Rust, Postgres 16+ with `pgvector`, an OpenRouter API key, and one auth source. Voyage powers the default 

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-29"]
    y-axis "stars" 65 --> 80
    line [66, 70, 71, 72, 74, 66, 77, 78, 79, 79]
```

2026-10-27 66 → 2026-11-29 79（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `38813b7fae44` · [字段定义](../../DATASET.md)*
