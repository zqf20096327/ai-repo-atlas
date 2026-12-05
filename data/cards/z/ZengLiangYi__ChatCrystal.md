# ZengLiangYi/ChatCrystal

⭐ 65 · TypeScript · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/ZengLiangYi/ChatCrystal) · [官网](https://zengliangyi.github.io/ChatCrystal/) · 个人维护 · 中文 README

**本地优先的 AI 编程对话知识库：导入沉淀、语义检索、MCP 记忆**

面向使用 AI 编程 agent 的开发者的本地优先 PKM 应用：后台自动同步并解析 32 种 agent harness 的会话记录（含 WSL 内会话），将对话蒸馏为带标题、摘要、结论与标签的结构化笔记，提供基于嵌入的语义搜索与标签共现知识图，并通过 CLI 与 MCP 工具让 agent 回读和写回经验。LLM 与嵌入 provider 可分开配置，对话解析缓存为本地 gzip 快照（自清理 512 MB/30 天）。提供 Windows 安装包、npm 全局 CLI 与 Docker Compose 云部署。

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

- 从 32 种 agent harness 自动同步并解析 AI 编程对话（含 Windows 读取 WSL 会话）
- 对话蒸馏为结构化笔记，嵌入语义搜索带关系感知扩展
- 标签共现知识图与 MCP 工具供 agent 回读/写回经验
- 三种运行形态：Windows 桌面安装包、npm CLI/Web、Docker Compose 自托管

## 适用场景

- 把散落在 Claude Code、Codex、Cursor 等工具里的对话沉淀成可检索笔记
- 多设备间自托管同步 AI 编程历史
- 让 agent 通过 MCP 复用过往问题的解决经验
- 本地语义搜索自己的 AI 编程知识

## 场景标签

`知识库管理` `知识图谱` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: **Local-first AI PKM for coding conversations**
> L27: It turns scattered AI coding conversations into structured notes, semantic search, a tag knowledge graph, Markdown 
> L58: - **Exposes CLI and MCP tools** so agents can recall and write back reusable experience.

## 星数曲线

```mermaid
xychart-beta
    title "ZengLiangYi/ChatCrystal 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-23", "2026-11-28", "2026-12-05"]
    y-axis "stars" 59 --> 66
    line [61, 60, 62, 63, 64, 65, 65]
```

2026-11-02 61 → 2026-12-05 65（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4b90e34b3d88` · [字段定义](../../DATASET.md)*
