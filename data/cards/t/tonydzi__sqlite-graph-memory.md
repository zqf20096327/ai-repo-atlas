# tonydzi/sqlite-graph-memory

⭐ 21 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/tonydzi/sqlite-graph-memory) · [官网](https://pypi.org/project/sqlite-graph-memory/) · 个人维护 · 中文 README

**为 Claude Code/Cursor/Codex 提供 markdown 笔记图谱记忆的 MCP 服务器**

一个本地 MCP 服务器：读取用户已有的 markdown 笔记文件夹（兼容 Obsidian vault），以其中已写好的 [[wikilinks]] 作为图谱，向量检索找入口点后沿链接跳转实现联想式召回。索引为本地文件，首次运行下载约 1.1 GB 嵌入模型，无需账号或 API key，只读笔记。提供 sgm-index/sgm-ask CLI、--ab 对照召回效果与可选 --rerank 二次排序，通过 uvx 或 pip 安装，支持 torch 或 ONNX Runtime 后端。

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

- 以用户已写的 [[wikilinks]] 构建图谱，无需 LLM 抽取
- 本地索引文件，无 API key、无账号，只读不改笔记
- --ab 命令并排展示普通检索与链接跳转的召回差异
- 支持 Claude Code/Cursor/Codex/VS Code/Gemini CLI 等客户端接入

## 适用场景

- 让编码 agent 跨会话召回我在笔记里记录的决策
- 在 Obsidian vault 上做基于链接的联想式检索
- 用 --ab 对比评估链接跳转对召回的增益

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L8: - **Connect** it to Claude Code, Cursor or Codex, so your assistant looks things up on its own.
> L121: vector search finds the entry points, the `[[wikilinks]]` you already wrote are the graph.
> L142: - You run locally in Claude Code, Codex, Cursor or another MCP client, with shell access. A web chat cannot instal

## 星数曲线

```mermaid
xychart-beta
    title "tonydzi/sqlite-graph-memory 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-06", "2026-12-10", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 17 --> 22
    line [18, 20, 21, 20, 21, 21]
```

2026-12-01 18 → 2027-01-02 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `474f6c5c615a` · [字段定义](../../DATASET.md)*
