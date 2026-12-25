# govinargo-labs/cheesedb

⭐ 19 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/govinargo-labs/cheesedb) · [官网](https://cheesedb.dev) · 组织维护

**面向 AI agent 记忆的可溯源数据库引擎，支持按来源级联遗忘**

用 Go 标准库编写的嵌入式数据库引擎，为 AI agent 记忆设计：每条记忆必须记录来源，删除来源时可沿依赖链递归清除其派生的全部记忆（Fair/Strict 两种模式），并提供磁盘级擦除与哈希链防篡改历史。可作为 Go 库嵌入、通过 cheesedb 命令行、MCP 服务器（供 Claude Code/Cursor 等使用）、HTTP 服务器或 Python 客户端使用；语义检索需自配 OpenAI 兼容嵌入模型，无模型时其余功能照常。当前为 preview 状态，未经独立安全审查，API 与磁盘格式在 v1.0 前可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按来源递归遗忘：一次调用清除该来源及其派生的深层记忆链
- 磁盘级擦除并可 cheesedb find 逐字节验证
- 记录哈希链防篡改，打开时自动校验
- agent 间通过 token 隔离，防止被注入的工具越权访问

## 适用场景

- 为 agent 记忆系统提供可追溯、可撤销的存储层
- 来源被证实错误时连带清除 agent 基于它形成的结论
- 需要满足用户数据删除请求并证明已物理擦除
- 多 agent 场景下隔离各 agent 的私有记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A database engine purpose-built for AI memory.
> L36: Written in Go with the standard library only. Use it as an embedded Go library, from the `cheesedb` command, from C
> L55: - **Every memory records its sources.** A memory is stored with the sources (or other memories) it was learned from

## 星数曲线

```mermaid
xychart-beta
    title "govinargo-labs/cheesedb 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-20", "2026-12-25"]
    y-axis "stars" 13 --> 20
    line [14, 15, 17, 18, 19, 19]
```

2026-11-26 14 → 2026-12-25 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `126202e540c9` · [字段定义](../../DATASET.md)*
