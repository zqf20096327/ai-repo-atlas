# strands-agents/stash

⭐ 64 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/strands-agents/stash) · [官网](https://strandsagents.com/docs/user-guide/stash) · 组织维护

**给 agent 的文件系统化上下文工作区：记忆/知识库/MCP 挂载为一个目录**

Strands Stash 是一个为 agent 提供有状态工作区的开源库：把 AgentCore Memory、Bedrock 知识库、web search、MCP 服务器等上下文来源挂载为一个目录，agent 用 ls/cat/grep/jq 等已有工具读取文件，只有被读取的内容进入上下文窗口。守护进程管理每个挂载点，支持搜索、工具调用与会话写回记忆。处于 preview 阶段，支持 Linux（x86-64/arm64）与 Apple silicon macOS，与 Claude Code、Codex、Kiro、Strands agents 配合使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将多种上下文来源挂载为单一目录，agent 用 ls/cat/grep/jq 读取
- 会话写回 AgentCore Memory，下个会话延续工作上下文
- 通过 stash attach 向 CLAUDE.md/AGENTS.md 注入指令与钩子
- 提供 Rust 守护进程，支持 MCP 服务器与插件接入

## 适用场景

- 把 agent 的大型工具结果落盘，避免撑满上下文窗口
- 让 agent 跨会话保留并延续工作记忆
- 统一接入 Bedrock 知识库与 MCP 工具供 agent 检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Give your agent its context as files: memory, knowledge bases, and MCP tools in one directory.
> L30: Stash mounts your context sources as one directory of files: AgentCore Memory,
> L37: Stash works with Claude Code, Codex, Kiro, and Strands agents. It is in preview,

## 星数曲线

```mermaid
xychart-beta
    title "strands-agents/stash 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25"]
    y-axis "stars" 16 --> 68
    line [20, 26, 33, 38, 46, 51, 54, 55, 59, 61, 62, 63, 64, 64]
```

2026-12-03 20 → 2026-12-25 64（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `dc1e652096c1` · [字段定义](../../DATASET.md)*
