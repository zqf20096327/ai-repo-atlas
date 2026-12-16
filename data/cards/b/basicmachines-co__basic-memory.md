# basicmachines-co/basic-memory

⭐ 4,950 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/basicmachines-co/basic-memory) · [官网](https://basicmemory.com) · 组织维护

**给 AI 客户端提供 Markdown 本地持久记忆的 MCP 服务器**

以 MCP 服务器形式为 Claude、Codex、Cursor、ChatGPT 等 AI 客户端提供持久化记忆层：知识以本地 Markdown 文件存储，支持人机双向读写与同步，Observations 与 wikilinks 构成知识图，支持语义检索（可选 cross-encoder 重排序）。提供本地安装（uv，需 Python 3.12+，AGPL-3.0）与付费云托管两条路径；另从同一源码树发布 Claude Code 插件、共享技能、Hermes 与 OpenClaw 插件及 Pydantic AI 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 知识以本地 Markdown 存储，AI 与人读写同一批文件
- MCP 协议接入，兼容多种 AI 客户端与 IDE
- Observations + wikilinks 构成知识图，支持语义检索与可选重排序
- 官方发布 Claude Code 插件、技能包、Hermes/OpenClaw 插件

## 适用场景

- 让 AI 助手跨会话记住项目上下文，不必每次重新解释
- 在 Obsidian 中查看并编辑 AI 写下的笔记
- 团队共享一个知识库供成员与其 AI 助手共同使用

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L29: lives as Markdown files that both you and your AI can read, write, and
> L37: - **MCP-native.** Works with every major AI client and IDE.
> L177: agent packages. The core Python package, Claude Code plugin, shared skills,

## 星数曲线

```mermaid
xychart-beta
    title "basicmachines-co/basic-memory 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 4569 --> 4984
    line [4603, 4612, 4625, 4635, 4647, 4659, 4674, 4691, 4712, 4718, 4736, 4751, 4764, 4789, 4813, 4826, 4837, 4852, 4859, 4878, 4898, 4908, 4915, 4925, 4938, 4950]
```

2026-11-17 4,603 → 2026-12-16 4,950（+347）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `a095ca7e5f68` · [字段定义](../../DATASET.md)*
