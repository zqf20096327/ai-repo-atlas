# membaseai/membase

⭐ 223 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/membaseai/membase) · [官网](https://membase.com) · 组织维护

**为 AI agent 提供统一记忆层的 SDK、CLI 与 MCP server**

Membase 为 AI agent 提供记忆层：事实、文档、网页与 Claude/ChatGPT 聊天导出写入单一记忆，各 AI 通过 SDK 或 MCP 读取，避免在模型或工具间切换时重复说明。本仓库是开发者侧组件，提供 Python 与 TypeScript 客户端、membase 命令行和 MCP server；记忆存于托管账户或本地（membase-ai[local]，需 OPENAI_API_KEY）。自报在 LoCoMo/LongMemEval_S/DMR 上的准确率数字。MIT 许可。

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

- Python/Type SDK、membase CLI 与 MCP server 三种接入方式
- 托管与本地（membase-ai[local]）两种记忆存储模式
- 写入后异步学习，支持 wait=True 与状态/原因反馈
- 提供 Claude、ChatGPT、Cursor、Codex、Gemini CLI、OpenCode、Cline 的 MCP 配置说明

## 适用场景

- 让多个 AI 客户端共享同一份用户/项目记忆
- 为自建 agent 应用加入长期记忆能力
- 在本地环境离线保存与检索 agent 记忆
- 导入 Claude/ChatGPT 聊天记录建立记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: Membase is the memory layer for AI agents. It keeps one memory for everything you and your agents
> L29: This repository is the developer side: Python and TypeScript clients, the `membase` command line
> L97: ## MCP

## 星数曲线

```mermaid
xychart-beta
    title "membaseai/membase 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 137 --> 230
    line [144, 146, 154, 164, 176, 197, 198, 205, 209, 215, 222, 221, 222, 223, 223]
```

2026-12-03 144 → 2027-01-01 223（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4f1adb2f7379` · [字段定义](../../DATASET.md)*
