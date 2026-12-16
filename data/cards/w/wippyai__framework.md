# wippyai/framework

⭐ 70 · Lua · MPL-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/wippyai/framework) · [官网](https://wippy.ai) · 组织维护

**为开发者在 Wippy 运行时上构建 AI agent 应用的 Lua 组件库**

Wippy 官方的 Lua 组件 monorepo，为 Wippy 运行时上的并发 AI agent 应用开发提供基础构件：actor 模型原语、LLM 统一接口（文本生成、tool calling、embeddings）、HTTP 服务、SQL/文件系统/键值存储、安全认证、会话管理与向量检索等模块。采用配置驱动架构，支持多 agent 系统构建；提供 BDD 测试框架与运行时回归测试（make test-runtime）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 模块提供会话管理、tool calling、委派与 token 用量跟踪
- llm 模块统一接口：文本生成、tool calling 与 embeddings
- actor 模型原语与 channel/process 并发机制
- embeddings 模块支持向量嵌入与语义检索

## 适用场景

- 在 Wippy 运行时上构建多 agent 系统
- 通过 Lua 组件接入 LLM 做文本生成与工具调用
- 为 agent 应用添加会话持久化与语义搜索

## 场景标签

`Agent 框架` `多智能体` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L13: A comprehensive monorepo of essential Lua components that expose Wippy's core functionality and abstractions.
> L14: Provides the foundational building blocks for developing concurrent AI agent applications,

## 星数曲线

```mermaid
xychart-beta
    title "wippyai/framework 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-16"]
    y-axis "stars" 69 --> 71
    line [70, 70]
```

2026-12-13 70 → 2026-12-16 70（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a22ec8be929e` · [字段定义](../../DATASET.md)*
