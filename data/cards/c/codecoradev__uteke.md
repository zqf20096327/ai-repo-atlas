# codecoradev/uteke

⭐ 299 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/codecoradev/uteke) · [官网](https://uteke.app) · 组织维护

**给 AI agent 提供本地长期记忆的 MCP 服务（Rust 单二进制）**

以 MCP 服务器形式为 AI agent 提供长期记忆：单条 Rust 二进制、离线运行、无需 API key，首次运行下载约 200 MB 嵌入模型。检索路径零 LLM 调用，本地向量与 SQLite FTS5 全文搜索经 RRF 融合排序；支持 Rooms 多 agent 共享记忆与作者归属、时间点回溯（--at）、关系图、记忆衰减与墓碑机制。通过 Claude Code、Cursor、Codex 等 MCP 客户端或 CLI 接入，可自托管或使用 Uteke Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制，离线运行，检索路径零 LLM 调用（CPU 即可）
- 本地向量 + SQLite FTS5 全文搜索融合排序（RRF）
- Rooms 多 agent 共享记忆，带作者归属与跨 agent 回忆
- 时间点回溯、关系图、自动去重与记忆衰减

## 适用场景

- 让 Claude Code/Cursor 等多个 agent 共享同一份长期记忆
- 本地敏感数据场景下自托管 agent 记忆库
- 跨会话保留部署方式、项目决策等事实供 agent 回溯

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Long-term memory for any AI agent.
> L150: |**Any MCP client**|stdio (`uteke-mcp`) or Streamable HTTP (`uteke-serve`) · transports|

## 星数曲线

```mermaid
xychart-beta
    title "codecoradev/uteke 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 283 --> 300
    line [284, 285, 286, 287, 288, 289, 290, 289, 291, 292, 293, 294, 295, 296, 299, 299]
```

2026-11-08 284 → 2026-12-08 299（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c62f89f1ba6e` · [字段定义](../../DATASET.md)*
