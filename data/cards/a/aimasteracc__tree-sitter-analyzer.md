# aimasteracc/tree-sitter-analyzer

⭐ 61 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/aimasteracc/tree-sitter-analyzer) · 组织维护

**为 AI 编码代理提供跨语言代码结构分析服务的 MCP 服务器**

以 tree-sitter 为解析核心、SQLite+FTS5 为索引的本地代码智能服务，为 AI 编码代理提供调用图、符号搜索、结构化查询、影响面（blast radius）分析、项目 A–F 健康评分等能力。以 8 个 MCP 工具加 CLI 两种方式暴露，响应为 JSON envelope 并附 verdict 判定，全部计算在本机完成、无遥测。支持 13 种语言，跨语言绑定按语言族做门控校验。要求 Python 3.10+，依赖 uv/uvx 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 MCP 工具（含 set_project_path），输出标准 JSON envelope 与 verdict 判定
- 支持 13 种语言，跨语言绑定由语言族门控并以可执行测试约束
- 提供 BM25 符号搜索、调用图/影响面、健康评分、架构约束 DSL 与 Mermaid/UML 导出
- 本地运行、无遥测，agent 与 shell 共享同一查询界面（378 个 CLI flags）

## 适用场景

- 让 Claude Code/Cursor 等代理查询符号定义、引用与调用层级
- 重构前评估改动影响面并做 safe-to-edit 检查
- 对项目做 A–F 健康评分、死代码与复杂度分析
- PR 审查中的 AST 差异与影响半径报告

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: TSA indexes your codebase with tree-sitter and serves correct call graphs, symbol search, and structural queries to 
> L13: * **Built agent-native.** 8 MCP tools (plus `set_project_path`) provide structured JSON output and verdict envelope
> L210: The 8 MCP tools expose indexed queries and direct source analysis (plus `set_project_path`).

## 星数曲线

```mermaid
xychart-beta
    title "aimasteracc/tree-sitter-analyzer 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-11-06 61 → 2026-12-06 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `01a46f7c0060` · [字段定义](../../DATASET.md)*
