# thatsme/giulia

⭐ 74 · Elixir · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/thatsme/giulia) · 个人维护

**给单机 Elixir 开发者的持久化代码智能守护进程，供 AI 助手跨会话取上下文**

以 Elixir/OTP 编写的常驻后台守护进程，对 Elixir/Phoenix 代码库做 AST 级静态分析、属性图构建、运行时 BEAM 内省与语义搜索，结果经 80+ REST 端点与 MCP（75 个工具）提供给外部 LLM 客户端；本身不调用 LLM、不修改源码。通过 CubDB 持久化实现重启后免重扫，支持多项目隔离与每 5 分钟自动更新 GitHub 克隆。面向单用户单主机，无团队认证；添加仓库会在容器内编译其代码，官方提示仅添加可信仓库。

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

- 通过 REST API 与 MCP 向 LLM 客户端提供 75 个工具
- CubDB 持久化与增量重扫，重启后无需重建索引
- 支持 GitHub 仓库克隆（含私有仓库令牌）与本地文件夹两种项目来源
- 集成 Credo、Dialyzer、Sobelow、ExCoveralls 等工具结果到知识图

## 适用场景

- 让 AI 编码助手跨会话保留 Elixir 项目的代码上下文
- 分析 Phoenix/OTP 代码库的依赖图、影响面与死代码
- 通过分布式 Erlang 对运行中的 BEAM 节点做性能画像

## 场景标签

`语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: > **Giulia is the eyes, not the brain.** It analyzes your codebase and serves structured data over REST and MCP. You
> L13: Solo Elixir developers and consultants working on real-world Phoenix / OTP codebases who want their AI assistant to
> L171: The key is the `GIULIA_MCP_KEY` of the `.env` file (Build and Start). After changing it, run `docker compose up -d

## 星数曲线

```mermaid
xychart-beta
    title "thatsme/giulia 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-15", "2026-12-18", "2026-12-25"]
    y-axis "stars" 73 --> 76
    line [74, 75, 74, 74]
```

2026-11-26 74 → 2026-12-25 74（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5d234ea8f3d0` · [字段定义](../../DATASET.md)*
