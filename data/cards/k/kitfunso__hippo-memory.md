# kitfunso/hippo-memory

⭐ 809 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**为多编码 agent 提供共享本地记忆库的工具**

Hippo 把你在某个编码 agent 会话中纠正过的规则与错误写入仓库内 .hippo/ 存储（SQLite 加可提交的 markdown 镜像），其他 agent 从同一存储读取，跨 agent 切换不丢失记忆。写入默认零模型调用，检索为关键词搜索加可选本地 Transformers.js 嵌入（约 480MB，可用 --no-embeddings 跳过）。提供 Claude Code 插件、Gemini CLI 扩展、MCP server（13 个工具）、本地 dashboard、每日定时从 git 提交学习，以及记忆衰减、pin、supersede 与 outcome 反馈机制。需 Node.js 22.16+。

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

- 多 agent 共享一个记忆存储，支持 Claude Code、Codex、Cursor、Gemini CLI 及任意 MCP 客户端等
- 默认路径零 LLM 调用存储与关键词检索，嵌入器为本地 Transformers.js（可选 API 嵌入）
- 记忆衰减/pin/supersede/outcome 反馈与 git 提交学习（hippo learn --git、hippo sleep）
- markdown 镜像可 grep、commit、在 PR 中评审，Obsidian 可作为 vault 浏览

## 适用场景

- 多个编码 agent 之间共享我教过的规则与教训，切换工具不重头再来
- 把 agent 记忆作为可读可提交的文件纳入团队代码评审
- 减少 agent 在后续会话中重复已纠正过的错误

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L23: Works with:    Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, Pi, OpenClaw, OpenCode,
> L58: `hippo init` creates a `.hippo/` store in the project, adds a short block to an existing `CLAUDE.md` or `AGENTS.md`
> L152: |Any MCP client|`hippo mcp`, 13 tools|

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 792 --> 809
    line [793, 794, 795, 794, 793, 795, 796, 799, 801, 802, 803, 805, 807, 808, 808]
```

2026-11-17 793 → 2026-12-16 808（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `01f6fe6142e2` · [字段定义](../../DATASET.md)*
