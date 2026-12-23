# aimasteracc/tree-sitter-analyzer

⭐ 61 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/aimasteracc/tree-sitter-analyzer) · 个人维护 · 中文 README

**为 AI 编码代理提供跨语言代码结构与调用图索引的 MCP 服务器**

基于 tree-sitter 对代码库建立 SQLite/FTS5 索引，向 AI 编码代理提供调用图、符号搜索、影响面（blast radius）、项目健康度 A–F 评级与结构性查询。以 8 个 MCP 工具（含 set_project_path）加 CLI 形式交付，响应为带 verdict 字段的 JSON envelope；跨语言绑定按语言族门控，全部处理在本地完成、无遥测。面向使用 Claude Code、Cursor 等 MCP 客户端的开发者，安装依赖 Python 3.10+ 与 uv，1.30.0 移除了 search-content 与 find-and-grep 两个命令。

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

- 8 个 MCP 工具输出 JSON envelope 与 verdict（SAFE/UNSAFE 等）判定
- 跨语言绑定按语言族门控，由可执行测试保证
- 项目健康度 A–F 评级、BM25 符号搜索、Mermaid 调用图导出
- 附带 tsa-* 技能包与 378 个 CLI 参数

## 适用场景

- 让 Claude Code/Cursor 等代理查询符号定义、引用与调用链
- 重构前评估改动的影响面与受影响测试
- 对项目做健康度评级与死代码/复杂度检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Code intelligence AI agents can trust** — correct cross-language structure across the supported language inventory
> L9: TSA indexes your codebase with tree-sitter and serves correct call graphs, symbol search, and structural queries to 
> L13: * **Built agent-native.** 8 MCP tools (plus `set_project_path`) provide structured JSON output and verdict envelope

## 星数曲线

```mermaid
xychart-beta
    title "aimasteracc/tree-sitter-analyzer 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-11-24 61 → 2026-12-23 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `d46c22e7de6f` · [字段定义](../../DATASET.md)*
