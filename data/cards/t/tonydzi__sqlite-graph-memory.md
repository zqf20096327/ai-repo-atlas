# tonydzi/sqlite-graph-memory

⭐ 21 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/tonydzi/sqlite-graph-memory) · [官网](https://pypi.org/project/sqlite-graph-memory/) · 个人维护

**为 Claude Code 等 agent 提供基于本地 markdown 笔记的 MCP 记忆服务**

一个 MCP 服务器：读取用户已有的 markdown 笔记文件夹（兼容 Obsidian vault），以其中已有的 [[wikilinks]] 作为图结构，结合向量检索实现关联召回，索引存为单个本地 SQLite 文件。提供 sgm-index/sqm-ask CLI、--ab 对照模式（普通搜索与链接跟随并列输出）及可选 --rerank。通过 uvx/pip 安装，注册到 Claude Code、Cursor、Codex、VS Code、Zed、Windsurf、Gemini CLI 等客户端。仅读取笔记、索引留在本地，无需 LLM API key；[lite] 变体用 ONNX Runtime 避免 PyTorch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以用户已写的 [[wikilinks]] 构建图，向量检索找入口、链接跟随做召回
- --ab 对照模式并列展示 DIRECT 与 ASSOCIATIVE 两种召回结果
- 单个 SQLite 文件索引，仅读取笔记、无需 API key 与图数据库
- 支持 Claude Code/Cursor/Codex/VS Code/Zed/Windsurf/Gemini CLI 的 MCP 接入配置

## 适用场景

- 让 coding agent 跨会话记住你笔记中已记录的决定
- 在 Obsidian vault 上做基于链接的关联检索
- 排查纯向量搜索召回不到的笔记（通过图跳数命中）

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L8: - **Connect** it to Claude Code, Cursor or Codex, so your assistant looks things up on its own.
> L36: For people who keep a folder of markdown notes (an Obsidian vault works) and want their coding agent to recall what
> L121: vector search finds the entry points, the `[[wikilinks]]` you already wrote are the graph.

## 星数曲线

```mermaid
xychart-beta
    title "tonydzi/sqlite-graph-memory 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-06", "2026-12-10", "2026-12-21"]
    y-axis "stars" 16 --> 22
    line [17, 18, 20, 21, 21]
```

2026-11-22 17 → 2026-12-21 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e34f8ceadec8` · [字段定义](../../DATASET.md)*
