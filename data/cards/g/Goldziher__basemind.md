# Goldziher/basemind

⭐ 127 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Goldziher/basemind) · [官网](https://basemind.ai) · 个人维护

**为编码 agent 提供代码/git/文档上下文索引的 MCP 服务与 CLI**

用 Rust 实现的本地索引层：扫描项目代码（tree-sitter，300+ 语言）、git 历史、文档（PDF/Office 等）与 agent 记忆，通过 MCP server 和配套 CLI 提供给编码 agent，返回带文件路径、行号与签名的结果以减少读取整文件的 token 消耗。提供 agent 间共享线程与收件箱的通信机制，支持 Claude Code、Codex、Cursor 等 10+ 种 harness 的插件安装，另有团队共享配置与数据目录安全隔离设计。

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

- 以 MCP 工具提供代码大纲、符号引用、git blame/diff、文档与记忆检索
- 每个工具均有同参 CLI 命令，支持 --json 输出
- tree-sitter 解析 300+ 语言，JS/TS/Python/Java 支持定义精确解析
- 按 hash 去重存储内容，后台 daemon 单写者维护索引增量更新

## 适用场景

- 让 Claude Code 等 agent 用结构化查询代替通读整个文件以省 token
- 在多 agent 并行开发时通过共享线程与收件箱协调任务
- 让 agent 按语义检索项目中的 PDF/Office/笔记本等文档并引用出处
- 团队通过提交 basemind.toml 统一索引范围与规则配置

## 场景标签

`Agent 记忆` `多智能体` `语义搜索` `文档解析` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The context and communication layer for coding agents.**
> L111:     "basemind": { "command": "basemind", "args": ["serve"] }
> L205: `basemind scan` reads a project once, in parallel. It maps the code with [tree-sitter] across

## 星数曲线

```mermaid
xychart-beta
    title "Goldziher/basemind 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-13", "2026-12-19"]
    y-axis "stars" 118 --> 128
    line [119, 120, 123, 124, 125, 126, 127, 127]
```

2026-11-12 119 → 2026-12-19 127（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a57fe942e0f9` · [字段定义](../../DATASET.md)*
