# ZengLiangYi/ChatCrystal

⭐ 67 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/ZengLiangYi/ChatCrystal) · [官网](https://zengliangyi.github.io/ChatCrystal/) · 个人维护 · 中文 README

**开发者的本地优先 AI PKM：沉淀 AI 编码对话为可复用知识**

面向使用 AI 编码 agent 的开发者的本地优先个人知识管理应用：从 32 种 agent harness（Claude Code、Codex CLI、Cursor 等）后台同步会话记录，解析为带标题、摘要、结论与标签的结构化笔记，支持基于嵌入的语义检索与标签知识图谱，并通过 CLI 与 MCP 工具让 agent 检索和写回经验。提供 Windows 桌面安装包、npm 全局安装的 CLI/Web 模式与 Docker 云端自托管部署；需自行配置 LLM 与嵌入 provider，README 另给出 WSL 会话读取与 gzip 快照缓存等机制说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台自动同步 32 种 agent harness 的会话记录，支持读取 Windows WSL 内的 agent 会话
- 语义检索与标签共现知识图谱
- CLI 与 MCP 工具供 agent 检索、写回经验
- 桌面安装包、npm CLI、Docker Compose 云端部署三种形态

## 适用场景

- 把散落的 Claude Code/Cursor 对话整理成结构化笔记
- 语义搜索自己历史会话中的解决方案
- 让 agent 通过 MCP 复用过往编码经验
- 多设备自托管同步 AI 会话知识库

## 场景标签

`知识库管理` `知识图谱` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: **Local-first AI PKM for coding conversations**
> L29: It turns scattered AI coding conversations into structured notes, semantic search, a tag knowledge graph, Markdown 
> L57: - **Distills conversations into structured notes** with titles, summaries, conclusions, snippets, and tags.

## 星数曲线

```mermaid
xychart-beta
    title "ZengLiangYi/ChatCrystal 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-22", "2026-12-31"]
    y-axis "stars" 64 --> 68
    line [65, 66, 67, 67]
```

2026-12-02 65 → 2026-12-31 67（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ca30f7b0c26a` · [字段定义](../../DATASET.md)*
