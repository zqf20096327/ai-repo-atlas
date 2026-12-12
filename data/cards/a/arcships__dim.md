# arcships/dim

⭐ 682 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/arcships/dim) · [官网](https://dimagent.com) · 组织维护

**面向开发者的插件化事件驱动通用 agent 运行时**

Dim 是一个通用 agent 范式的实现，核心是事件驱动的 Timeline 与完全插件化的运行时：Rust/TypeScript/Python 插件可为 agent 提供新动作与使用信号，并支持在同一会话内自我编写、加载与重载 TypeScript 工具。提供 CLI、Web workspace、App Server 与 ACP/MCP 协议接入，支持只读权限模式、分支会话与事件回放观测。当前以 Rust alpha（npm 包 dimcode-alpha）与独立 nightly 构建分发，早期 TypeScript CLI 经 dimcode npm 包分发。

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

- 事件驱动 Timeline 连接感知与行动，分支可恢复状态且不重复已执行动作
- 插件运行时：Rust/TypeScript/Python 三语言插件，会话内自写工具并热重载
- 接入 ACP 与 MCP 协议，Rust harness 可作为库嵌入
- 只读权限模式与项目自带条目默认禁用的安全机制

## 适用场景

- 在代码仓库中做只读调查并跨文件追踪问题
- 为 agent 编写自定义插件扩展其动作与理解能力
- 通过 ACP 客户端托管 dima 会话
- 用分支并行探索两条调查线索并共享工作区

## 场景标签

`Agent 框架` `编码 Agent` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Dim is a paradigm for general-purpose agents that grow into the environments they inhabit.**
> L11: An event-driven Timeline connects what an agent senses to what it does next. The runtime is built entirely from plu
> L60: |Model providers|Aimux connects the harness to OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, Gemin

## 星数曲线

```mermaid
xychart-beta
    title "arcships/dim 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 679 --> 683
    line [680, 681, 682, 682]
```

2026-12-05 680 → 2026-12-12 682（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `bcba709ea594` · [字段定义](../../DATASET.md)*
