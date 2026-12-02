# anovruzov/NeuralGraph

⭐ 85 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/anovruzov/NeuralGraph) · [官网](https://myceliclabs.com) · 个人维护

**本地优先的记忆引擎，为 AI 助手提供可溯源的长期记忆**

Rust 编写的双层仓库：可安装助手 neuralgraph-memory 从对话与文档中提取记忆，经时间对账与来源记录后存入 SQLite（向量相似度 + FTS5/BM25 混合检索），供 Claude Code、Claude Desktop、Codex、Cursor 跨会话保留记忆并回溯原始出处、撤销错误记录；研究层 neuralgraph-research 实现共振激活、Electron 遍历与 Hebbian 可塑性检索。通过 MCP（stdio/Streamable HTTP）接入桌面客户端，附带 CLI、Web 仪表盘与 API。安装依赖本地模型服务（Ollama/LM Studio），提供 --fake-llm 无模型演示路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从对话/文档提取记忆并保留可回溯的来源出处
- MCP 服务器接入 Claude Desktop/Code、Codex、Cursor，配置合并不覆盖
- SQLite 向量 + FTS5/BM25 混合检索与排序融合
- --fake-llm 确定性路径可在不下载模型的情况下演示完整流程

## 适用场景

- 让 Claude Code/Claude Desktop 跨会话记住我的事实信息
- 需要记忆答案能回溯到原始文档出处的助手场景
- 在无云端 API 的本地环境运行长期记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L58: ||Installable assistant: `neuralgraph-memory`|NeuralGraph associative engine: `neuralgraph-research`|
> L65: The product is useful today: Claude Code, Claude Desktop, Codex and Cursor can retain memories across sessions, rec
> L207: The MCP server reports the name `neuralgraph-chat-memory` (protocol/server version 1.0.0); the installed binary is

## 星数曲线

```mermaid
xychart-beta
    title "anovruzov/NeuralGraph 星数(近 10 点)"
    x-axis ["2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-02"]
    y-axis "stars" 79 --> 158
    line [151, 152, 151, 100, 97, 96, 87, 86, 85, 85]
```

2026-10-30 151 → 2026-12-02 85（-66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `59ddf8d08da8` · [字段定义](../../DATASET.md)*
