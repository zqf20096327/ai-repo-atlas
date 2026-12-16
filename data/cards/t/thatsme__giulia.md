# thatsme/giulia

⭐ 75 · Elixir · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/thatsme/giulia) · 个人维护

**为 AI 编码客户端提供持久化代码情报的 Elixir 守护进程**

以 Elixir/OTP 构建的本地代码情报守护进程：常驻后台进程对 Elixir/Phoenix 项目做 AST 级静态分析、构建 Property Graph、通过分布式 Erlang 连接运行中的 BEAM 节点做运行时自省、支持语义检索，并 ingestion Credo/Dialyzer 等外部工具输出。分析结果经 92 个 REST 端点与 79 个 MCP 工具暴露给外部 LLM 客户端，自身不调用 LLM、只读不写用户文件。面向单用户单机环境，三层数据存储经 Docker Compose 双容器运行。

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

- 92 个 REST 端点 + MCP 服务器（79 工具）双接入面，只读数据服务
- AST 索引/属性图/嵌入在 ETS+CubDB+ArcadeDB 三层存储中跨会话保温
- 经分布式 Erlang 对运行中 BEAM 节点做运行时自省并与静态分析融合
- Cytoscape.js 图可视化：依赖图、热力图、爆炸半径、枢纽图

## 适用场景

- 让 Claude Code 等 MCP 客户端跨会话保持 50k+ 行 Elixir 项目的上下文
- 查询模块依赖图、耦合度与爆炸半径后再做重构决策
- 连接运行中的 BEAM 节点做性能剖析
- 查看 dead code 与 Credo/Dialyzer 警告叠加的分析报告

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: > **Giulia is the eyes, not the brain.** It analyzes your codebase and serves structured data over REST and MCP. You
> L13: Giulia is a persistent, local-first code intelligence daemon built in Elixir/OTP. It runs as a long-lived backgroun
> L86: Set `GIULIA_MCP_KEY` in your env / compose before starting; the MCP server only loads if it's set. Once wired, your

## 星数曲线

```mermaid
xychart-beta
    title "thatsme/giulia 星数(近 4 点)"
    x-axis ["2026-11-17", "2026-11-26", "2026-12-15", "2026-12-16"]
    y-axis "stars" 72 --> 76
    line [73, 74, 75, 75]
```

2026-11-17 73 → 2026-12-16 75（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `813771713d6f` · [字段定义](../../DATASET.md)*
