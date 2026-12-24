# etherfunlab/eros-engine

⭐ 81 · Rust · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护 · 中文 README

**为 AI 陪伴产品提供记忆、关系状态与角色一致性的 Rust 引擎**

以 Rust 编写的 AI 陪伴引擎，核心是四个 crate：core（领域逻辑）、llm（模型接入）、store（Postgres+pgvector 持久化）与 HTTP 服务端。提供两层记忆、六维好感度演化、角色决策引擎、结构化用户画像、SSE 流式聊天与可打断语音通道、群聊（1 用户+最多 7 角色）、约会与世界模拟。OpenRouter 为默认模型路由，可经 [providers] 接入 OpenAI 兼容端点；需自备 Postgres 与认证源，官方 Web 客户端闭源。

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

- 两层记忆与周年回顾：稳定事实+关系弧线、日期化事件与日志
- 六维好感度模型，写入有梯度衰减，影响语气、深度甚至是否回复
- PDE 决策引擎可选用 LLM judge，生成前选定动作与内在状态
- BYOK/BYOC：终端用户可自带端点与密钥，角色卡可密封于请求中

## 适用场景

- 为 AI 陪伴应用构建跨会话的记忆与关系状态后端
- 搭建需要角色长期人设一致的虚拟角色聊天服务
- 实现可打断、低延迟的语音陪伴对话通道
- 将引擎库嵌入自己的 Rust 服务做日志/教练/导师类产品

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
    x-axis ["2026-11-25", "2026-12-03", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 77 --> 82
    line [79, 78, 79, 80, 81, 81]
```

2026-11-25 79 → 2026-12-24 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `981796507764` · [字段定义](../../DATASET.md)*
