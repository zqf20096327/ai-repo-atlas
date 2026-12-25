# Codrihub/memora

⭐ 41 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Codrihub/memora) · [官网](https://memora.codrihub.tech) · 组织维护

**AI agent 的自托管长期记忆库：markdown + MCP 读写**

自托管的 AI agent 记忆库：笔记以纯 markdown 文件存放在 git 支持的文件夹中，agent 通过 MCP 协议的 89 个工具读写，用户通过 Web UI 浏览、编辑和治理。单个 Rust 二进制在同一端口提供 HTTP API、MCP 端点、Web UI 和实时更新，状态存于内嵌 SQLite。内置笔记 agent Mnemo 可用用户自备的 API key 检索和整理笔记；支持每 agent 的 API key/OAuth、权限范围与隐私规则。通过 npm、Docker、原生安装脚本或源码部署。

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

- 89 个 MCP 工具覆盖笔记、搜索、图遍历、历史与导入导出
- 笔记为带 frontmatter 与 wikilinks 的纯 markdown，git 版本历史可 diff 与恢复
- 内置 notes agent Mnemo，支持子 agent 并行、图表预览与多语言
- 每 agent 独立 API key/OAuth，带 scope、工具开关与隐私规则

## 适用场景

- 给 Claude Code 等 MCP 客户端接入持久长期记忆
- 在浏览器中浏览和治理 agent 产出的知识库
- 团队用 markdown + Kanban 管理与 agent 协作的知识

## 场景标签

`Agent 记忆` `知识库管理` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L21: Memora is a self-hosted memory vault for AI agents. Notes are plain markdown
> L22: files in a git-backed folder. Agents read and write them over the Model Context
> L68: - **Mnemo, a built-in notes agent.** Chat with your notes in the browser or the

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `401cd140ad77` · [字段定义](../../DATASET.md)*
