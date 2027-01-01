# strands-agents/stash

⭐ 64 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/strands-agents/stash) · [官网](https://strandsagents.com/docs/user-guide/stash) · 组织维护

**给 agent 提供文件系统形式持久化工作区的上下文管理工具**

Strands Stash 以 Rust 编写，将 agent 的上下文来源（AgentCore Memory、知识库、MCP 服务器、S3、本地存储等）挂载为一个目录，agent 用已有的 ls/cat/grep/jq 工具读取，只让被读取的内容进入上下文窗口；daemon 进程管理挂载、执行搜索与工具调用，并可将每轮对话写回长期记忆供下个会话使用。通过 stash attach 向 CLAUDE.md/AGENTS.md 写入指令并挂 hook。当前处于 preview 阶段，支持 Linux（x86-64/arm64）与 Apple silicon macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将多种上下文来源挂载为单一目录，agent 用 ls/cat/grep/jq 直接读取
- 会话写回 AgentCore Memory，跨会话保留工作上下文
- 同时作为 MCP 服务器提供 search 与 tool call 能力
- 提供 npm、pipx/uv 与安装脚本三种安装方式

## 适用场景

- 让编码 agent（Claude Code/Codex/Kiro）把记忆与知识库当文件读取
- 把大体积工具结果写入挂载目录，避免全部进入上下文窗口
- 为无 AWS 账户的场景提供本地存储记录 agent 笔记

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L30: Stash mounts your context sources as one directory of files: AgentCore Memory,
> L104: A small daemon runs next to the agent and owns each mount. When a mount starts,
> L110: `stash attach` adds a short block of instructions to the agent's `CLAUDE.md`,

## 星数曲线

```mermaid
xychart-beta
    title "strands-agents/stash 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2027-01-01"]
    y-axis "stars" 16 --> 68
    line [20, 26, 33, 38, 46, 51, 54, 55, 59, 61, 62, 63, 64, 64]
```

2026-12-03 20 → 2027-01-01 64（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4afe13935464` · [字段定义](../../DATASET.md)*
