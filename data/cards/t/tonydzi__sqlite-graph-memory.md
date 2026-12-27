# tonydzi/sqlite-graph-memory

⭐ 20 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/tonydzi/sqlite-graph-memory) · [官网](https://pypi.org/project/sqlite-graph-memory/) · 组织维护

**为 Claude Code/Cursor/Codex 提供基于 markdown 笔记wikilink图的记忆 MCP 服务器**

一个 MCP 服务器与 CLI 工具集（sgm-index/sgm-ask/sgm-mcp），读取用户已有的 markdown 笔记文件夹（兼容 Obsidian vault），以其中的 [[wikilinks]] 构建图，结合向量检索做联想式召回，供编码助手跨会话查询笔记。索引为本地文件，只读原笔记，首次运行下载约 1.6 GB 搜索模型，无需账号或 API key。支持 torch 与 ONNX Runtime 两种后端，提供 --ab 对照模式与 --rerank 可选重排。通过 pip/uvx 安装，为 Claude Code、Cursor、Codex、VS Code、Zed、Windsurf、Gemini CLI 等客户端给出配置方法。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 以笔记中已有的 [[wikilinks]] 作为图结构，无需 LLM 抽取关系
- 本地索引文件，只读原笔记，无需 API key
- --ab 模式并列展示普通检索与链接跟随召回结果
- 支持 torch 与 ONNX Runtime（[lite]）双后端，索引互相兼容

## 适用场景

- 让编码助手在新会话中召回此前笔记里记录的决策与事实
- 在 Obsidian vault 上做基于链接的联想式笔记检索
- 对比纯向量检索与图链接检索在自有笔记上的效果

## 场景标签

`Agent 记忆` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L8: - **Connect** it to Claude Code, Cursor or Codex, so your assistant looks things up on its own.
> L121: vector search finds the entry points, the `[[wikilinks]]` you already wrote are the graph.
> L142: - You run locally in Claude Code, Codex, Cursor or another MCP client, with shell access. A web chat cannot instal

## 星数曲线

```mermaid
xychart-beta
    title "tonydzi/sqlite-graph-memory 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-06", "2026-12-10", "2026-12-26", "2026-12-27"]
    y-axis "stars" 16 --> 22
    line [17, 18, 20, 21, 20, 20]
```

2026-11-26 17 → 2026-12-27 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `eb3ad7255292` · [字段定义](../../DATASET.md)*
