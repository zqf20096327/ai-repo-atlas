# Codrihub/memora

⭐ 41 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Codrihub/memora) · [官网](https://memora.codrihub.tech) · 组织维护

**给 AI Agent 的自托管记忆库：Markdown 笔记经 MCP 读写**

自托管的 Agent 记忆库：笔记为纯 Markdown 文件，存放于 git 管理的文件夹，Agent 通过 MCP（89 个工具）读写，用户通过 Web UI 浏览、编辑与治理。单个 Rust 二进制在同端口提供 HTTP API、MCP 端点与 Web UI，状态存于内嵌 SQLite。内置笔记 Agent Mnemo，使用用户自己的 OpenAI/Anthropic/OpenAI 兼容 API key，无网页、shell 或彻底删除权限；每个 Agent 可配独立密钥、范围与隐私规则。通过 npm、Docker 或原生安装脚本部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 89 个 MCP 工具覆盖笔记、搜索、图遍历、历史、看板等
- 笔记为 Markdown + [[wikilinks]]，git 提交可 diff 与恢复
- Mnemo 笔记 Agent 支持子 Agent 并行与工具/隐私白名单
- 单进程单端口承载 API、MCP、UI 与 WebSocket

## 适用场景

- 为多个 AI Agent 提供长期记忆与共享知识库
- 在浏览器中与自己的笔记对话并让 Agent 整理笔记
- 让 Agent 与人工编辑并存，外部改动可审计与恢复

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L21: Memora is a self-hosted memory vault for AI agents. Notes are plain markdown
> L22: files in a git-backed folder. Agents read and write them over the Model Context
> L52: - **MCP for agents.** 89 tools for notes, folders, search, tags, graph traversal,

## 星数曲线

```mermaid
xychart-beta
    title "Codrihub/memora 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 10 --> 43
    line [12, 13, 14, 16, 17, 18, 19, 36, 39, 40, 41]
```

2026-11-26 12 → 2026-12-25 41（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b14f69cfe9f3` · [字段定义](../../DATASET.md)*
