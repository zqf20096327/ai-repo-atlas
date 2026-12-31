# talirezun/the-curator

⭐ 111 · JavaScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/talirezun/the-curator) · 个人维护

**把文档整理成交互式 markdown 知识库并供 AI agent 跨会话续用**

本地桌面应用（macOS/Windows/Linux），把用户加入的 PDF、Markdown、文本、CSV 等源文件由 AI 读入并生成相互链接的 wiki 页面，Ask 功能回答问题时给出编号来源。本地优先：文件与 key 留在本机，无官方服务器与账号，备份走用户自己的 GitHub，wiki 可在 Obsidian 中以图谱查看。通过 MCP 与 Claude Code、Codex 等 coding agent 连接，使 agent 能读写该知识库并在不同会话、模型、机器间续接工作；也支持团队经 GitHub 共享主题。应用本身免费，AI 调用费用由用户自己的 provider key 承担；13 个 Shared Brain 相关文件为 source-available 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 PDF/Markdown/文本/CSV 生成相互链接的 wiki 页面与编号来源回答
- 通过 MCP 连接 Claude Code、Codex、Antigravity、OpenCode 等 agent，支持跨会话/模型/机器续接
- 本地优先：无服务器无账号，文件存本机，备份到用户自己的 GitHub，可在 Obsidian 中打开
- 团队经 GitHub 共享 wiki，个人保留私有 brain 并只推送选定主题

## 适用场景

- 把自己的阅读资料沉淀成可溯源提问的个人知识库
- 让多个 coding agent 共享一份记忆并在会话间继续工作
- 小组在自有 GitHub 上共同维护一份共享 wiki

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L10: The Curator is an app for your computer that turns what you read into a wiki that grows with every source. Your tea
> L49: **For agents:** in Setup, press **Connect** for Claude Code, the Claude app, Codex, Antigravity or OpenCode. You se
> L68: **Why files, and why a wiki?** A search looks through your documents again for every question. The Curator reads ea

## 星数曲线

```mermaid
xychart-beta
    title "talirezun/the-curator 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-19", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 107 --> 112
    line [108, 109, 110, 111, 111]
```

2026-12-02 108 → 2026-12-31 111（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7528cb07b034` · [字段定义](../../DATASET.md)*
