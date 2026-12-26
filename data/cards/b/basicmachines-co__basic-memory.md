# basicmachines-co/basic-memory

⭐ 5,093 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/basicmachines-co/basic-memory) · [官网](https://basicmemory.com) · 组织维护

**给 AI 客户端提供本地 Markdown 知识记忆的 MCP 服务器**

以本地 Markdown 文件为存储的知识记忆服务，通过 MCP 协议接入 Claude、Codex、Cursor、ChatGPT 等 AI 客户端，让 AI 与人读写、搜索同一批笔记；Observations 与 wikilinks 构成知识图谱，支持语义搜索与可选的 cross-encoder 重排，并提供渐进式工具发现（按只读/破坏性/幂等标注工具行为）。本地版为 AGPL-3.0 开源，经 uv 安装、Python 3.12+ 运行；另提供付费托管云版（$19/mo 起）支持跨设备同步与备份。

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

- AI 与人类读写同一批本地 Markdown 文件，双向同步
- Observations 与 wikilinks 构成知识图谱上下文
- 语义搜索，可选 cross-encoder 重排
- MCP 原生：支持 Claude Desktop/Code、Codex、Cursor、VS Code、ChatGPT 等客户端

## 适用场景

- 让 AI 助手跨会话记住项目上下文，不必重复说明
- 用 Obsidian 与 AI 共同维护同一套 Markdown 笔记库
- 团队共享一个知识库供成员及其 AI 助手读写

## 场景标签

`知识库管理` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L29: lives as Markdown files that both you and your AI can read, write, and
> L37: - **MCP-native.** Works with every major AI client and IDE.
> L197: This repository is also the canonical home for Basic Memory's host-native

## 星数曲线

```mermaid
xychart-beta
    title "basicmachines-co/basic-memory 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4681 --> 5130
    line [4718, 4736, 4751, 4764, 4789, 4813, 4826, 4837, 4852, 4859, 4878, 4898, 4908, 4915, 4925, 4938, 4950, 4963, 4992, 5010, 5025, 5040, 5047, 5053, 5071, 5079, 5093]
```

2026-11-27 4,718 → 2026-12-26 5,093（+375）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `6942cc78190c` · [字段定义](../../DATASET.md)*
