# nanafy/memhole

⭐ 79 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/nanafy/memhole) · [官网](https://memhole.dev) · 个人维护

**为多个编码 agent 提供本地共享聊天记忆的检索层**

memhole 在本机自动保存 Claude Code、Codex、Antigravity、pi、opencode 等编码 agent 的每段聊天并建立索引，任一 agent 可通过 MCP 按语义与精确词检索全部历史，回答附原文与日期。无需账号与 API key，首次启动下载模型并索引已有聊天；支持接入 Obsidian/笔记文件夹与自建同步服务器。安装通过 claude/codex 插件市场完成，需 Node 22+。许可对 100+ 人或百万美元营收以上公司收费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动保存并索引所有 agent 的聊天，支持语义与精确词混合检索
- Claude Code、Codex、Antigravity、pi、opencode 共享同一份记忆
- 任何支持 MCP 的 agent 均可接入检索
- 全本地索引，无账号、无 API key，支持自建同步服务器

## 适用场景

- 隔周回到项目时询问上次进行到哪里
- 跨 agent 查询此前在 Codex 里做过的决定
- 长聊天被压缩后找回被摘要丢弃的上下文

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L16:  memhole saves every chat by itself, on your machine, and lets every agent search all of it.
> L66:  it in Codex, ask in Claude Code. Any other agent that speaks MCP can search it too. Agents

## 星数曲线

```mermaid
xychart-beta
    title "nanafy/memhole 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 86
    line [4, 18, 35, 40, 66, 74, 79]
```

2026-12-10 4 → 2026-12-17 79（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f12d279347f2` · [字段定义](../../DATASET.md)*
