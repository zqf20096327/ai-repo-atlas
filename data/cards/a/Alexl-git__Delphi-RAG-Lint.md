# Alexl-git/Delphi-RAG-Lint

⭐ 24 · Pascal · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Alexl-git/Delphi-RAG-Lint) · [官网](https://www.delphi-rag-lint.com) · 个人维护

**给 Delphi 开发者与 AI 助手提供代码索引、检查与重构**

面向 Delphi/RAD Studio 的代码智能工具：维护项目代码索引（766 条 lint 规则，515 条默认启用，166 条可自动修复），支持符号问答、调用图与变更影响分析、45 种图表查询、文档注释生成、重命名与组件转换等重构，以及双向字段仓库。以 CLI、LSP（Zed/VS Code）、MCP 服务器（供 Claude/Cursor 等 AI 助手调用）和 RAD Studio 13 插件四种形态提供。运行时为纯 Object Pascal，本机运行，无云端 AI；图表输出依赖 Graphviz 的 dot.exe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 766 条 lint 规则（含污点分析），166 条可自动修复
- 45 种图表/问答查询（调用图、变更影响、架构图等），每行结论可回溯到 file:line
- MCP 服务器与 CLI 供 AI 助手直接查询索引
- 进程外编译诊断，IDE 不冻结

## 适用场景

- 在 RAD Studio 或 VS Code 中获得 Delphi 代码诊断与调用图
- 让 Claude/Cursor 通过 MCP 查询项目符号与调用关系而非 grep
- 批量检查 Pascal/SQL/DFM 代码并应用自动修复
- 将 Firebird 数据库字段信息与 Delphi 窗体/单元双向同步

## 场景标签

 · 领域:开发者工具/静态分析

## 证据(README 行号)

> L18: **Code intelligence for Delphi: explains, checks, documents and refactors your projects.**
> L22: **Use it as:** CLI tool &middot; LSP server (Zed / VS Code) &middot; MCP server (Claude / Cursor) &middot; RAD Stud
> L20: Pure Object Pascal at runtime -- no Python, Node, or Rust. No cloud AI.

## 星数曲线

```mermaid
xychart-beta
    title "Alexl-git/Delphi-RAG-Lint 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-27"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-28 23 → 2026-12-27 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3b8a4fad8c98` · [字段定义](../../DATASET.md)*
