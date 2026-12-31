# ghoststarz/agentbrain

⭐ 3 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ghoststarz/agentbrain) · 个人维护 · 中文 README

**跨端 AI 客户端的本地长期记忆后端：Markdown 真源 + FTS5 检索**

本机运行的记忆中介服务：以 Obsidian vault 的 Markdown 为唯一真源，SQLite FTS5 索引可随时重建，客户端经 HTTP 或 MCP 查询按预算裁剪的记忆片段。提供每 5 轮增量复盘与夜间复盘的自动笔记整理、公私双日记、状态页与认知文件维护、CJK 重叠二元组中文检索与证据打分。经 MCP stdio 可接入 Claude Desktop、Cursor 等支持 MCP 的客户端，另带 Hermes 的 MemoryProvider 插件。需 Python ≥ 3.11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown 真源与可重建的 SQLite FTS5 索引分离，运行时目录独立于 vault
- HTTP 与 MCP 双通道，14 个记忆/日记/多模态 MCP 工具
- CJK 重叠二元组中文检索，命中带证据分与弱证据标记
- 按端预算注入与索引层排除机制（日记/归档/BOX 不进主检索）

## 适用场景

- 让多个 CLI agent 跨端共享同一份长期记忆
- 把自研 agent 的记忆查询包成 retriever 接入 LangChain/LlamaIndex
- 以 MCP server 形式给支持 MCP 的客户端提供记忆工具

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L7: Hermes、Codex、Antigravity 这类 CLI/agent 各自只有自己那份会话记忆——换个端就断片，同一件事还可能留下两份互相矛盾的结论。mem-broker 把长期记忆放进一个 Obsidian vault（人可
> L68: 1. **接入层**：`server.py` 起标准库 HTTP 服务（默认 `127.0.0.1:18765`，只绑本地），`mcp_server.py` 起 MCP stdio 服务给 Codex / Antigravity 
> L144: 它不绑定 Hermes，也不要求客户端用同一套人格。**任何能发 HTTP 或说 MCP 的东西**都可以把它当自己的长期记忆：

## 星数曲线

```mermaid
xychart-beta
    title "ghoststarz/agentbrain 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `02d5b044c467` · [字段定义](../../DATASET.md)*
