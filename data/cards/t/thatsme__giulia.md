# thatsme/giulia

⭐ 74 · Elixir · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/thatsme/giulia) · 个人维护

**给 Elixir 开发者的本地代码智能守护进程，为 AI 客户端供持久上下文**

基于 Elixir/OTP 的本地守护进程，对代码库做 AST 级解析、构建属性图、通过分布式 Erlang 连接运行中 BEAM 节点做运行时内省，并提供语义搜索。自身不调用 LLM、不改动源码，以 80+ REST 端点与 76 个 MCP 工具向客户端（如 Claude 类助手）提供结构化数据。状态经 ETS 与 CubDB 持久化，重启无需重建；单用户单主机设计，无团队认证。Docker Compose 部署，worker 与 monitor 两个容器。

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

- AST 级代码智能：依赖图、耦合热图、爆炸半径、死代码检测，查询毫秒级
- 通过分布式 Erlang 连接运行中 BEAM 节点，融合静态与运行时数据
- MCP 集成：76 个工具暴露给 LLM 客户端，状态跨会话持久（CubDB）
- 摄取 Credo/Dialyzer/Sobelow/ExCoveralls 等工具输出并挂载到知识图顶点

## 适用场景

- 让 AI 编码助手跨会话保留 Elixir 项目上下文，避免每次冷启动
- 分析 5 万行以上 Phoenix/OTP 代码库的依赖与耦合
- 在 MCP 客户端中以工具调用形式查询项目图与运行时状态

## 场景标签

`语义搜索` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: > **Giulia is the eyes, not the brain.** It analyzes your codebase and serves structured data over REST and MCP. You
> L9: Giulia is a persistent, local-first code intelligence daemon built in Elixir/OTP. It runs as a long-lived background
> L171: The key is the `GIULIA_MCP_KEY` of the `.env` file (Build and Start). After changing it, run `docker compose up -d

## 星数曲线

```mermaid
xychart-beta
    title "thatsme/giulia 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-18", "2027-01-02"]
    y-axis "stars" 73 --> 76
    line [74, 75, 74, 74]
```

2026-12-03 74 → 2027-01-02 74（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4424cd9b268b` · [字段定义](../../DATASET.md)*
