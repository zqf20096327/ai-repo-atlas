# Cloto-dev/CPersona

⭐ 169 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Cloto-dev/CPersona) · [官网](https://cpersona.cloto.dev/) · 组织维护

**为 MCP 客户端代理提供单文件 SQLite 本地长期记忆的服务器**

以 MCP 服务器形式运行的本地记忆层，供 Claude Code、Codex、Claude Desktop、Cursor、VS Code 等客户端跨会话读写决策与事件记忆。数据存于单个 SQLite 文件，无账号无云端；内部不调用生成式模型，由代理自己写入摘要，reconstruct 工具回答时引用底层存储记录以示来源。向量检索与全文、关键词检索并行，无嵌入服务器时降级为关键词检索并在每次召回时提示。另提供只读 dashboard 查看存储内容，支持从 ChatGPT/Gemini/Obsidian 等迁移既有记忆。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 SQLite 文件本地存储，可用 sqlite3 .backup 直接备份
- 不内置生成式模型，reconstruct 引用存储记录实现可追溯回答
- 向量+全文+关键词三路检索，支持日文等无空格文字
- pro/lite 两种模式，附 OmniMemEval LongMemEval-S 自测基准与复现适配器

## 适用场景

- 让编码代理跨会话记住决策与上下文
- 把 ChatGPT/Gemini/Obsidian 里的既有记忆迁入本地统一管理
- 多代理多项目共享同一记忆库并按 project_id 隔离

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: CPersona is an MCP server that lets Claude Code, Codex, Claude Desktop, Cursor, VS Code
> L23: - **No language model inside.** CPersona never calls a generative model to store or recall.
> L81: Memories are kept per agent, and `project_id` and `channel` let several agents and projects share

## 星数曲线

```mermaid
xychart-beta
    title "Cloto-dev/CPersona 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-20", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 182
    line [12, 13, 14, 32, 157, 167, 167]
```

2026-12-04 12 → 2027-01-02 167（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8b62d8a24d98` · [字段定义](../../DATASET.md)*
