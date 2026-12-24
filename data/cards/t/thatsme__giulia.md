# thatsme/giulia

⭐ 74 · Elixir · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/thatsme/giulia) · 个人维护

**为 AI 编码助手提供持久化 Elixir 代码情报的本地守护进程**

以 Elixir/OTP 构建的常驻后台进程：通过 Sourceror AST 解析构建代码图谱（模块、依赖、耦合、死代码），经分布式 Erlang 接入运行中的 BEAM 节点做运行时内省，并提供语义搜索；结果以 REST API（82 个端点、8 类）与 MCP（75 个工具）暴露给任意 LLM 客户端。自身不调用 LLM、不编辑源码、不自主运行，仅提供结构化数据。CubDB 持久化支持跨会话热恢复，ArcadeDB 存储跨构建历史。当前为 pre-1.0，API 在次版本间可能变更；单用户单主机，无团队认证。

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

- AST 级代码情报 + Property Graph，查询预计算缓存
- 分布式 Erlang 运行时内省并与静态分析融合
- REST API 82 端点与 MCP 75 工具双通道暴露
- CubDB 热启动 + Merkle 树完整性校验，增量重扫

## 适用场景

- 让 AI 助手在多次会话间保持 Elixir 项目上下文
- 对 50k+ 行的 Phoenix/OTP 代码库做依赖与影响面分析
- 把 Credo/Dialyzer 等工具发现聚合到函数级图谱

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: > **Giulia is the eyes, not the brain.** It analyzes your codebase and serves structured data over REST and MCP. You
> L9: Giulia is a persistent, local-first code intelligence daemon built in Elixir/OTP. It runs as a long-lived background
> L82: Set `GIULIA_MCP_KEY` in your env / compose before starting; the MCP server only loads if it's set. Once wired, your

## 星数曲线

```mermaid
xychart-beta
    title "thatsme/giulia 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-15", "2026-12-18", "2026-12-24"]
    y-axis "stars" 72 --> 76
    line [73, 74, 75, 74, 74]
```

2026-11-25 73 → 2026-12-24 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `782aca51b449` · [字段定义](../../DATASET.md)*
