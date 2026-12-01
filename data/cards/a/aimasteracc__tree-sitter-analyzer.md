# aimasteracc/tree-sitter-analyzer

⭐ 61 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/aimasteracc/tree-sitter-analyzer) · 个人维护 · 中文 README

**为 AI 编码 agent 提供跨语言代码结构的 MCP 服务器**

基于 tree-sitter 解析源码并建立 SQLite+FTS5 本地索引，向 AI 编码 agent 提供 8 个 MCP 工具（导航、符号搜索、调用图、影响面、健康评分、编辑安全门等），响应为 JSON 信封并带 SAFE/UNSAFE 等判定字段。以 CLI（375 个参数）与 MCP 服务器双形态提供，需 Python 3.10+ 与 uv，100% 本地运行、无遥测。跨语言绑定按语言族门控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 MCP 工具 + 375 参数 CLI，JSON 信封含 verdict 判定字段
- tree-sitter 解析 + SQLite/FTS5 索引，BM25 符号搜索与语义搜索
- 项目 A–F 健康评分、架构约束 DSL、安全编辑门
- miswire-audit 检查跨语言名称冲突

## 适用场景

- 让 Claude Code/Cursor 等 agent 查询符号定义、引用与调用链
- 改动前评估影响面与安全可编辑性
- 生成 Mermaid 调用图与 UML 图用于文档
- 对代码库做健康与复杂度体检

## 场景标签

`编码 Agent` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L9: TSA indexes your codebase with tree-sitter and serves correct call graphs, symbol search, and structural queries to 
> L13: * **Built agent-native.** 8 MCP tools (plus `set_project_path`) provide structured JSON output and verdict envelope
> L210: The 8 MCP tools expose indexed queries and direct source analysis (plus `set_project_path`).

## 星数曲线

```mermaid
xychart-beta
    title "aimasteracc/tree-sitter-analyzer 星数(近 2 点)"
    x-axis ["2026-10-29", "2026-12-01"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-10-29 61 → 2026-12-01 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `e857acc32041` · [字段定义](../../DATASET.md)*
