# eleboucher/memini

⭐ 36 · Go · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/eleboucher/memini) · 个人维护

**给 MCP agent 提供持久记忆服务的服务器**

以 MCP 服务器形式运行的共享持久记忆服务：提供 remember/recall 工具，采用分层记忆（working/episodic/semantic/procedural）与向量+关键词混合检索，召回按相关性、访问时间与重要性复合重排并去重。LLM 为可选组件，无 LLM 时以标记启发式运行；嵌入依赖外部 OpenAI 兼容端点。单一 Go 二进制，存储可插拔（sqlite-vec 或 Postgres），带嵌入式管理 UI、REST 与 Prometheus 指标，提供 Helm 图表与各 agent 客户端插件。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分层记忆与向量+关键词混合检索，复合重排与召回时去重
- LLM 可选：无 LLM 时以启发式运行完整生命周期
- 单一 Go 二进制，SQLite 嵌入式到 Postgres/Kubernetes 可扩展
- 为 Claude Code、Cursor、Codex、opencode 等提供官方插件

## 适用场景

- 为多个 agent 提供共享的持久记忆后端
- 自托管团队级记忆服务并做命名空间隔离
- 在无 LLM 环境下仅用关键词模式运行记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: > A shared, persistent memory service for AI agents.
> L5: `memini` gives any MCP-capable agent (Claude Code, Cursor, Codex, opencode, Hermes, OpenClaw, Open WebUI) one place 
> L44: |Interfaces|REST + MCP (stdio and Streamable HTTP) + embedded web UI, sharing one service layer|

## 星数曲线

```mermaid
xychart-beta
    title "eleboucher/memini 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-10", "2026-12-14", "2026-12-24", "2026-12-25"]
    y-axis "stars" 33 --> 37
    line [34, 35, 34, 35, 36, 36]
```

2026-11-26 34 → 2026-12-25 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1782dab429ec` · [字段定义](../../DATASET.md)*
