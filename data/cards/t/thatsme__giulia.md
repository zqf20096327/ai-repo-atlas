# thatsme/giulia

⭐ 74 · Elixir · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/thatsme/giulia) · 个人维护

**面向 Elixir 开发者的本地代码智能守护进程，为 AI 客户端提供持久上下文**

以 Elixir/OTP 构建的常驻后台守护进程，为 Phoenix/OTP 代码库提供 AST 级代码智能、属性图、BEAM 运行时内省与语义搜索，经 88 个 REST 端点与 MCP（75 工具）对外提供只读数据；自身不调用 LLM、不修改文件，由外部客户端（如 Claude Code）作推理方。状态分三层存储（ETS/CubDB/ArcadeDB）支持跨会话热恢复；单用户单主机，pre-1.0 阶段 API 可能变动。v0.3.8 起弃用内置本地推理层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 80+ REST 端点与原生 MCP 集成（75 工具 + 5 资源模板）
- 三层存储（ETS + CubDB + ArcadeDB）跨会话热恢复，无冷启动重扫
- 静态分析与分布式 Erlang 运行时内省融合
- 可插拔接入 Credo/Dialyzer 等外部工具产出并挂载到图顶点

## 适用场景

- 让 AI 编码助手跨会话保留 50k+ LOC Elixir 项目的上下文
- 查看依赖图、爆炸半径与耦合热力图辅助重构决策
- 连接运行中的 BEAM 节点做性能剖析
- 集中呈现 Credo/Dialyzer 警告与死代码信息

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: > **Giulia is the eyes, not the brain.** It analyzes your codebase and serves structured data over REST and MCP. You
> L13: Giulia is a persistent, local-first code intelligence daemon built in Elixir/OTP. It runs as a long-lived backgroun
> L17: Solo Elixir developers and consultants working on real-world Phoenix / OTP codebases who want their AI assistant to

## 星数曲线

```mermaid
xychart-beta
    title "thatsme/giulia 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-26", "2026-12-06"]
    y-axis "stars" 71 --> 75
    line [72, 73, 74, 74]
```

2026-11-06 72 → 2026-12-06 74（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `86e4681c844d` · [字段定义](../../DATASET.md)*
