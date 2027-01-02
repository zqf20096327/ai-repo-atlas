# nanafy/memhole

⭐ 201 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/nanafy/memhole) · [官网](https://memhole.dev) · 个人维护

**给编码 agent 提供本地聊天记录搜索的插件：免手写交接笔记**

memhole 在本机逐字保存编码 agent（Claude Code、Codex 等）的对话并建立索引，任何 agent 可按语义与精确词搜索历史聊天，返回带日期的原句。安装后自动索引已有聊天并在每次回复后增量索引，页脚显示 mem ✓ 表示已保存。以 npm 全局安装或 Claude Code/Codex 插件形式分发，需 Node 22+；本地运行，无需账号或 API key。支持 MCP 接入、遗忘功能、自托管同步，并提供 LongMemEval-S 等基准的自报对比分数。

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

- 本地逐字保存各 agent 聊天并支持语义+精确词混合搜索
- 通过 hooks 在每次回复后增量索引，页脚显示 mem ✓ 状态
- MCP server 接入 Cursor、Claude Desktop 等 MCP 客户端
- 支持遗忘、按时间序追溯决策、自托管多机同步

## 适用场景

- 换新聊天或换 agent 时不用重写交接笔记，让 agent 自己查历史
- 同一个 bug 再现时追问上次是怎么修的
- 长时间中断后继续项目，问上次进展到哪里
- 把反复重复的要求沉淀成规则/技能

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L10:  memhole saves your chats on your PC word for word so any agent can search them and pull up what was actually&nbsp;
> L31: claude plugin marketplace add nanafy/memhole
> L69: pi mcp add memhole --exposure direct -- memhole mcp

## 星数曲线

```mermaid
xychart-beta
    title "nanafy/memhole 星数(近 21 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 220
    line [4, 18, 35, 40, 66, 74, 79, 87, 94, 106, 115, 117, 122, 133, 141, 154, 166, 182, 198, 201, 201]
```

2026-12-10 4 → 2027-01-02 201（+197）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bbceac2bb853` · [字段定义](../../DATASET.md)*
