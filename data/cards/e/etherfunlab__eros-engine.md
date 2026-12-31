# etherfunlab/eros-engine

⭐ 81 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护 · 中文 README

**给 AI 陪伴类产品提供记忆、关系状态与决策引擎**

以 Rust 编写的开源引擎，面向 AI 陪伴产品的有状态核心：提供两层记忆（共享层与每段关系私有层）、六维好感度演化模型、角色决策引擎（规则加可选 LLM judge）、完整聊天路径（SSE 流式、图像理解与生成、多模型路由与回退）、支持打断的语音回合、群聊（最多 64 个角色）以及约会与生活事件系统。以三个库 crate（core/store/llm）加 HTTP 服务形式提供，服务端经 Docker 镜像分发；需 Postgres 16+ 与 pgvector，OpenRouter key 在启动时必需，官方 Web 客户端闭源需自备 UI。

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

- 两层记忆与按日期归档的剧情/日记，纪念日召回
- 六维好感度模型带分级写入与时间衰减，影响回复与否
- 完整聊天路径：SSE 流式、图像请求、按任务选模型与回退、调用审计
- 支持 BYOK（终端用户自带端点与 key）与 BYOC（请求携带密封角色卡）

## 适用场景

- 为陪伴/角色聊天类产品提供持久记忆与关系状态后端
- 构建日记、教练、导师等长期认识同一用户的应用
- 自备 UI 接入 SSE 聊天与语音打断通道

## 场景标签

`模型网关` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source Rust engine for AI companions that feel real: persistent memory, an evolving relationship model, an
> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-31"]
    y-axis "stars" 77 --> 82
    line [79, 78, 79, 80, 81, 81]
```

2026-12-02 79 → 2026-12-31 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b73fddc8c572` · [字段定义](../../DATASET.md)*
