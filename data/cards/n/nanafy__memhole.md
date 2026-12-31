# nanafy/memhole

⭐ 198 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/nanafy/memhole) · [官网](https://memhole.dev) · 个人维护

**为编码 agent 提供本地聊天记录记忆检索的插件**

memhole 把用户与各编码 agent 的历史聊天逐字保存在本机，建立句子级混合检索索引（语义+精确词），agent 通过 hooks 与 MCP 服务器在每次回复后自动索引、在对话中搜索带日期的原文。支持 Claude Code、Codex、Antigravity、Hermes、pi、opencode 及通用 MCP 客户端，提供遗忘、决策时间线、跨项目文件追踪、重复诉求提炼规则等功能，可自建同步服务器跨机器同步。运行需 Node 22+，无需账号或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐字保存聊天到本机，agent 通过 MCP 与 hooks 搜索历史对话并返回带日期原文
- 句子级混合检索：语义+精确词，小本地模型重读 top hits 辅助排序，搜索不调用 LLM
- 支持 Claude Code/Codex/Antigravity/Hermes/pi/opencode 及任意 MCP 客户端
- 遗忘（带预览）、决策时间线、重复诉求提炼为规则、自建同步服务器

## 适用场景

- 换新聊天或切换 agent 时不用重写交接说明，直接问之前聊过什么
- 老 bug 复发时让 agent 查上次是怎么修的
- 长时间搁置的项目回来时问上次进行到哪一步
- 让 agent 搜索 Obsidian 笔记和 PDF 连同聊天记录一起检索

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L10:  memhole saves your chats on your PC word for word so any agent can search them and pull up what was actually&nbsp;
> L53: Restart `agy` after running this. It installs the MCP server, hooks, status line, and bundled skills. If `agy` asks
> L178:  How a search works on your PC with no LLM. You ask in plain words. memhole searches by meaning, one sentence at a

## 星数曲线

```mermaid
xychart-beta
    title "nanafy/memhole 星数(近 20 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 217
    line [4, 18, 35, 40, 66, 74, 79, 87, 94, 106, 115, 117, 122, 133, 141, 154, 166, 182, 198, 198]
```

2026-12-10 4 → 2026-12-31 198（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5b5872620014` · [字段定义](../../DATASET.md)*
