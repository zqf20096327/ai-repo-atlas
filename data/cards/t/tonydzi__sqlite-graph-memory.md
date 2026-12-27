# tonydzi/sqlite-graph-memory

⭐ 20 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/tonydzi/sqlite-graph-memory) · [官网](https://pypi.org/project/sqlite-graph-memory/) · 个人维护 · 中文 README

**为 Claude Code 等 coding agent 提供基于 markdown 笔记图谱记忆的 MCP 服务器**

读取用户已有的 markdown 笔记文件夹（兼容 Obsidian vault），以其中已写的 [[wikilinks]] 作为图结构，向量检索找入口、图跳转做联想召回；索引为本地 SQLite 文件，只读笔记、无需 API key 或账号。以 Python 包发布，通过 uvx 或 pip 运行，提供 sgm-index / sgm-ask CLI 和 MCP 服务器两种使用方式，并给出各客户端（Claude Code、Cursor、Codex、VS Code、Gemini CLI 等）的接入配置。默认 ONNX Runtime 后端，可用 SGM_BACKEND=torch 切换以使用 GPU。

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

- 以 [[wikilinks]] 为图、向量检索为入口的联想召回，--ab 对比直接检索与图跳转结果
- 本地索引文件，无图数据库、无 ETL、无服务端，无需 API key
- MCP 服务器支持 Claude Code、Cursor、Codex、VS Code、Gemini CLI、Zed、Windsurf 等客户端
- [lite] 版用 ONNX Runtime 免 PyTorch，约 155 MB 安装

## 适用场景

- 让 coding agent 跨会话记住我在自己笔记里写过的决策和结论
- 在 Obsidian vault 上做超出关键词匹配的关联检索
- 用 --ab 检验图链接对召回的实际增益

## 场景标签

`Agent 记忆` `RAG` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L8: - **Connect** it to Claude Code, Cursor or Codex, so your assistant looks things up on its own.
> L36: For people who keep a folder of markdown notes (an Obsidian vault works) and want their coding agent to recall what
> L103: **Cold-start timeout (0.3.5 and later).** The MCP server starts recall in a separate process with a default deadli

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5f7c6dc8d07a` · [字段定义](../../DATASET.md)*
