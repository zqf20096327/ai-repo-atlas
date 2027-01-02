# codecoradev/uteke

⭐ 351 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/codecoradev/uteke) · [官网](https://uteke.app) · 组织维护

**给 AI agent 提供本地运行的长期记忆（MCP）**

以单个 Rust 二进制形式提供的 agent 长期记忆服务，离线运行、无需 API key，首次运行下载约 200 MB 嵌入模型。通过 MCP（stdio 或 HTTP）供 Claude Code、Claude Desktop、Cursor、Codex 等客户端共享同一记忆库，检索路径为零 LLM 调用：本地向量与 SQLite 全文搜索经 RRF 融合排序，仅用 CPU。支持多 agent 共享 Rooms、时间点回溯、关系图与衰减，提供 self-host 与 Uteke Cloud 两种运行方式。检索在 LongMemEval-S 上自报 recall@5 98.2%，原始输出已提交可复算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制离线运行，检索路径零 LLM 调用、零 token 消耗
- MCP 接入多种 agent 客户端，Rooms 实现多 agent 共享记忆与作者归属
- 向量 + FTS5 全文经 RRF 融合检索，支持 --at 时间点回溯与墓碑拒绝值
- LongMemEval-S 成绩附原始输出与复算脚本

## 适用场景

- 让 Claude Code / Cursor 等多个 agent 共享同一份长期记忆
- 本地敏感数据不出机器的前提下保存 agent 会话记忆
- 复算或验证 agent 记忆基准成绩

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Long-term memory for any AI agent.
> L40: { "mcpServers": { "uteke": { "command": "uteke-mcp" } } }
> L120: - **One memory, every agent.** Claude Code, Claude Desktop, Cursor, Codex, Hermes and any MCP client share the sam

## 星数曲线

```mermaid
xychart-beta
    title "codecoradev/uteke 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 290 --> 356
    line [295, 296, 299, 332, 334, 336, 338, 340, 341, 344, 346, 347, 348, 349, 350, 351, 351]
```

2026-12-04 295 → 2027-01-02 351（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1c0f191e5aff` · [字段定义](../../DATASET.md)*
