# tinhien11/remem-mcp

⭐ 10 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/tinhien11/remem-mcp) · [官网](https://github.com/tinhien11/remem-mcp) · 个人维护

**为 AI 编码代理提供的本地长期记忆 MCP 服务器**

面向 AI 编码代理的 MCP 记忆服务器，本地存储于单个 SQLite 文件，结合 FTS5 与向量检索，支持错误自动捕获、上下文压缩后记忆重注入，以及基于 tree-sitter 的 CodeGraph 符号索引（9 种语言、6 策略调用解析）。通过 npx 一条命令自动检测 ZCode/Claude Code/Cursor 等代理并注册 MCP server 与 hooks，无需 API key、云端或数据库服务器；记忆可经 git 同步供团队共享。提供 40+ 子命令与 localhost Web UI。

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

- SQLite + FTS5 + 向量的混合检索，本地单文件存储，无需 API key 与云端
- 错误自动捕获并在下次尝试前注入修复；上下文压缩后记忆重注入
- CodeGraph 结构化代码索引：tree-sitter 解析 9 种语言、6 策略调用解析
- 记忆导出为 JSONL 提交至 git，实现团队共享

## 适用场景

- 让编码代理记住以往错误与决策，避免重复犯错
- 在上下文压缩后保留并恢复项目记忆
- 跨项目代码符号检索与调用者/影响面分析
- 团队通过 git 共享同一份代理记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: Local-first memory that survives context compaction. Learns from every error, injects fixes before the next attempt
> L20: Auto-detects ZCode, Claude Code, Cursor, Devin, Codex. Registers MCP server + hooks.
> L50:     ├── MCP tools ──▶ recall, capture, codegraph_*, wiki_*, feedback

## 星数曲线

```mermaid
xychart-beta
    title "tinhien11/remem-mcp 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b9f0021e9a5c` · [字段定义](../../DATASET.md)*
