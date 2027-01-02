# thatsme/giulia

⭐ 74 · Elixir · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/thatsme/giulia) · 个人维护

**为 Elixir 代码库提供持久化代码智能守护进程，供 AI 客户端查询**

以 Elixir/OTP 编写的长驻后台守护进程，对 Elixir/Phoenix 代码库做 AST 级静态分析、构建属性图、支持经分布式 Erlang 对运行中的 BEAM 节点做运行时内省，并提供语义搜索。全部能力经 REST API（docs 称 92 端点）与 MCP 暴露，自身不调用 LLM、不修改源码，由接入的 LLM 客户端做推理。状态经 ETS 与 CubDB 持久化以跨会话保留，ArcadeDB 可选用于保留各构建的图快照。单用户单主机，面向 5 万行以上 Elixir 项目的独立开发者。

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

- AST 级静态分析与属性图：依赖、中心度、影响范围、耦合热图、死代码检测
- 经分布式 Erlang 对运行 BEAM 节点做运行时内省并与静态分析合并
- ETS/CubDB 持久化实现跨会话温启动与增量重扫描，Merkle 树校验完整性
- REST API 与 MCP 双通道，接入后 LLM 客户端可见 76 个工具

## 适用场景

- 让 AI 助手跨会话保留对 Elixir 项目的分析上下文
- 查询代码库依赖图、影响范围与耦合指标辅助重构决策
- 为托管在 GitHub 的仓库自动跟随分支提交更新分析图
- 合并静态分析结果与运行时数据做性能画像

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: > **Giulia is the eyes, not the brain.** It analyzes your codebase and serves structured data over REST and MCP. You
> L13: Solo Elixir developers and consultants working on real-world Phoenix / OTP codebases who want their AI assistant to
> L9: Giulia is a persistent, local-first code intelligence daemon built in Elixir/OTP. It runs as a long-lived background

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e5d0e1a8600b` · [字段定义](../../DATASET.md)*
