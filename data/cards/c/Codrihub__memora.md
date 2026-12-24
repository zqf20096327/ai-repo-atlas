# Codrihub/memora

⭐ 40 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Codrihub/memora) · [官网](https://memora.codrihub.tech) · 组织维护

**自托管的 AI 代理长期记忆库，代理经 MCP 读写笔记**

Memora 将笔记以纯 Markdown 文件存放在 git 管理的文件夹中，AI 代理通过 MCP 的 89 个工具读写笔记、标签、图遍历、历史与 Kanban，用户在 Web UI 中浏览和治理；单个 Rust 二进制在 8400 端口同时提供 HTTP API、MCP、Web UI 与实时更新，状态存于内嵌 SQLite。内置笔记代理 Mnemo 可使用用户自备的 OpenAI/Anthropic/OpenAI 兼容 API key 进行问答与整理，无网页、shell 或彻底删除权限。每个代理可用作用域 API key 或 OAuth 独立授权与限制。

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
- 笔记为带 [[wikilinks]] 的纯 Markdown，git 提交可 diff 与恢复
- 内置代理 Mnemo 使用用户自备 API key，步骤可见且权限受限
- 每代理 API key/OAuth、作用域与隐私规则做细粒度控制

## 适用场景

- 让 Claude Code 等代理长期读写个人知识库
- 自托管管理代理可访问的笔记与权限范围
- 在浏览器中与笔记对话并查看代理每一步操作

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9 --> 42
    line [11, 12, 13, 14, 16, 17, 18, 19, 36, 39, 40]
```

2026-11-25 11 → 2026-12-24 40（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4757706a4ccb` · [字段定义](../../DATASET.md)*
