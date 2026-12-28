# basicmachines-co/basic-memory

⭐ 5,121 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/basicmachines-co/basic-memory) · [官网](https://basicmemory.com) · 组织维护

**给 AI 客户端提供持久记忆的 Markdown 知识图谱 MCP 服务器**

Basic Memory 以本地 Markdown 文件为存储，为 Claude、Codex、Cursor 等支持 MCP 的 AI 客户端提供可读写的知识图谱：观察与 wikilink 组成上下文，支持语义搜索与可选 cross-encoder 重排。AI 与人对同一批文件双向同步，亦兼容 Obsidian 直接读写。本地版 AGPL-3.0 免费、数据留在磁盘；另有付费云服务提供跨设备同步、快照备份，并通过 rclone 与本地双向同步。提供 Claude Code 插件、共享 skills 及 Hermes、OpenClaw、Pydantic AI 集成包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Markdown 文件为存储的本地优先知识图谱，AI 与人类读写同一批文件
- MCP 服务器接入 Claude Desktop/Code、Codex、Cursor、VS Code、ChatGPT 等客户端
- 语义搜索带可选 cross-encoder 重排；支持 Postgres+Milvus 部署存向量
- 官方提供 Claude Code 插件、SKILL.md 技能包与 Hermes/OpenClaw/Pydantic AI 集成

## 适用场景

- 让 AI 助手跨会话记住项目背景，不用重复解释
- 在 Obsidian 与 AI 之间共享同一份笔记库
- 离线/隔离环境下本地管理 AI 对话知识
- 团队通过云工作区共享一个知识库供人与 agent 协作

## 场景标签

`知识库管理` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L29: lives as Markdown files that both you and your AI can read, write, and
> L37: - **MCP-native.** Works with every major AI client and IDE.
> L69: uv tool install basic-memory

## 星数曲线

```mermaid
xychart-beta
    title "basicmachines-co/basic-memory 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 4714 --> 5158
    line [4751, 4764, 4789, 4813, 4826, 4837, 4852, 4859, 4878, 4898, 4908, 4915, 4925, 4938, 4950, 4963, 4992, 5010, 5025, 5040, 5047, 5053, 5071, 5079, 5093, 5102, 5121]
```

2026-11-29 4,751 → 2026-12-28 5,121（+370）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c45b731132ce` · [字段定义](../../DATASET.md)*
