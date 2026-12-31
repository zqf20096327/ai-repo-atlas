# codecoradev/uteke

⭐ 351 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/codecoradev/uteke) · [官网](https://uteke.app) · 组织维护

**给 AI agent 提供本地长期记忆的 MCP 服务**

单个 Rust 二进制实现的 agent 长期记忆存储：记忆以本地向量与 SQLite 全文检索融合排序，通过 MCP（stdio 或 HTTP）供 Claude Code、Cursor、Codex 等客户端共享同一记忆库，检索路径无 LLM 调用、纯 CPU 运行。README 给出 LongMemEval-S 基准的 recall@5 数字及原始输出供复算，并说明自托管与 Uteke Cloud 两种运行方式；首次运行需下载约 200 MB 嵌入模型。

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

- 单二进制、离线运行，检索路径 0 LLM token、纯 CPU
- 向量 + FTS5 全文融合排序（RRF），本地嵌入模型下载一次
- Rooms 多 agent 共享记忆，带作者归属与时间点回溯（--at）
- 兼容任何 MCP 客户端，非 MCP agent 可走 CLI

## 适用场景

- 让 Claude Code/Cursor/Codex 跨会话记住用户偏好与项目上下文
- 多个 agent 共享同一份团队记忆并区分写入者
- 数据不出本机的自托管记忆后端

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L40: { "mcpServers": { "uteke": { "command": "uteke-mcp" } } }
> L120: - **One memory, every agent.** Claude Code, Claude Desktop, Cursor, Codex, Hermes and any MCP client share the sam

## 星数曲线

```mermaid
xychart-beta
    title "codecoradev/uteke 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 289 --> 356
    line [294, 295, 296, 299, 332, 334, 336, 338, 340, 341, 344, 346, 347, 348, 349, 350, 351]
```

2026-12-02 294 → 2026-12-31 351（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `8b3d059e900e` · [字段定义](../../DATASET.md)*
