# gowtham0992/link

⭐ 252 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/gowtham0992/link) · [官网](https://gowtham0992.github.io/link/) · 个人维护

**给本地 AI agent 提供共享 Markdown 记忆层的工具**

Link 是一个开源的本地 agent 记忆层：多个 agent（Claude Code、Cursor、Codex 等）共享同一份本机 Markdown 记忆库，原始资料整理为可查阅的 wiki，明确的记忆请求经用户审批后才写入。记忆层本身不使用 LLM，保存、去重、召回为确定性流程；已审批的记忆可携带规则，在 agent 调用工具前进行检查，并提供会话接收清单。通过 CLI、MCP、插件与菜单栏应用交付，支持 brew/pip 安装。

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

- 多个 agent 共享一份本地 Markdown 记忆，写入需用户审批
- 记忆层无 LLM 参与写路径，去重与召回为确定性流程
- 已审批规则在 agent 工具调用前检查（支持 ask/deny 等动作）
- 提供 lnk CLI、MCP 接入与 macOS 菜单栏应用

## 适用场景

- 让多个编码 agent 跨会话记住我的偏好与项目决策
- 在 agent 执行危险命令前强制人工审批
- 把散落的笔记整理成可被 agent 检索的本地 wiki

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L106: Link is an open-source memory layer for local AI agents. Raw sources become an
> L108: memories. Agents retrieve compact, source-backed context through the CLI, MCP,
> L5:  Local memory for AI agents.

## 星数曲线

```mermaid
xychart-beta
    title "gowtham0992/link 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 225 --> 254
    line [227, 228, 229, 231, 232, 233, 234, 236, 238, 241, 242, 243, 246, 250, 252, 252]
```

2026-12-03 227 → 2027-01-01 252（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a4f6acc35cfb` · [字段定义](../../DATASET.md)*
