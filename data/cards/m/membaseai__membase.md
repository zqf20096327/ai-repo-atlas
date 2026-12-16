# membaseai/membase

⭐ 222 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/membaseai/membase) · [官网](https://membase.com) · 组织维护

**给 AI agent 提供统一记忆层的 SDK/CLI/MCP 服务**

Membase 为 AI agent 提供记忆层：用户与 agent 的事实、文档、网页、聊天导出写入一份统一记忆，各模型与工具经 SDK 或 MCP 读取，避免每次切换工具重新说明背景。本仓库为开发者侧：Python/TypeScript 客户端、membase 命令行与 MCP server；记忆可托管于 Membase 账户，或经 membase-ai[local] 本地运行。写入即时受理、后台学习，搜索在学成后可命中；本地模式需要 OPENAI_API_KEY，托管模式需要 MEMBASE_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Python 与 TypeScript SDK、membase CLI 及 MCP server
- 本地模式 membase-ai[local] 与托管 API 使用相同的路由与数据形状
- 支持媒体（照片/视频/音频）记忆的本地 add/ask
- 给出 LoCoMo/LongMemEval_S/DMR 基准结果与 token 用量对比

## 适用场景

- 让 Claude Code、Cursor 等工具通过 MCP 共享同一份记忆
- 在应用中写入事实、文档，供任意 AI 检索提问
- 导入 Claude/ChatGPT 聊天记录形成可查询记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20: Membase is the memory layer for AI agents. It keeps one memory for everything you and your agents
> L28: This repository is the developer side: Python and TypeScript clients, the `membase` command line

## 星数曲线

```mermaid
xychart-beta
    title "membaseai/membase 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 136 --> 229
    line [143, 144, 146, 154, 164, 176, 197, 198, 205, 209, 215, 222]
```

2026-11-22 143 → 2026-12-16 222（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `165cceef9c7d` · [字段定义](../../DATASET.md)*
