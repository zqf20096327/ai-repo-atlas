# nanafy/memhole

⭐ 133 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/nanafy/memhole) · [官网](https://memhole.dev) · 个人维护

**为编码 agent 提供本地聊天记忆索引与检索的插件**

memhole 将用户与编码 agent（Claude Code、Codex、Antigravity、pi、opencode 等）的历史聊天在本地建立原始对话索引，不做 LLM 摘要，支持语义与关键词混合检索，每条回复后自动更新并在状态栏显示索引完成标记。提供 MCP server 供任意 MCP 客户端接入，可跨多个 agent 共享同一本地数据库，并处理决策反转、遗忘、重复请求转规则等场景。运行依赖 Node 22+，无需账号与 API key；支持自托管同步服务器。README 自述了与 MemPalace 的基准对比数据。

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

- 本地索引原始聊天记录而非 LLM 摘要，检索结果带日期
- 提供 MCP server，可接入 Cursor、Claude Desktop 等 MCP 客户端
- 多个 agent 共享同一本地索引，可跨 agent 查询历史
- 支持笔记文件夹与 Obsidian vault、PDF 检索及自托管同步

## 适用场景

- 换用另一个编码 agent 或开新会话时找回此前聊天的上下文
- 查询此前为什么否决了某个方案、后来是否推翻过决定
- 把跨会话重复提出的要求保存为规则或技能

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15:  memhole indexes your chats locally as the original conversations, not LLM-written summaries. When a summary drops 
> L52: Restart `agy` after running this. It installs the MCP server, hooks, status line, and bundled skills. If `agy` asks
> L69: memhole hooks add pi

## 星数曲线

```mermaid
xychart-beta
    title "nanafy/memhole 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 145
    line [4, 18, 35, 40, 66, 74, 79, 87, 94, 106, 115, 117, 122, 133]
```

2026-12-10 4 → 2026-12-24 133（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `63af058b8910` · [字段定义](../../DATASET.md)*
