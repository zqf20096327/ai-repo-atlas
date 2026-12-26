# Alexl-git/Delphi-RAG-Lint

⭐ 24 · Pascal · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Alexl-git/Delphi-RAG-Lint) · [官网](https://www.delphi-rag-lint.com) · 个人维护

**Delphi 代码索引与 lint 工具，供 IDE 与 AI 助手查询**

面向 Delphi/Object Pascal 项目的代码索引、lint 与重构工具：维护包含 757 条规则（546 条默认启用、166 条可自动修复）的代码索引，供 AI 助手和 IDE 查询而非逐文件搜索。提供 CLI、LSP 服务器（Zed/VS Code）、MCP 服务器（Claude/Cursor）与 RAD Studio 13 插件四种使用形态。纯 Object Pascal 运行时，无 Python/Node/Rust 依赖，无云端 AI，全部在本机运行。文档与下载以官方网站为准，README 可能滞后。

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

- 757 条 lint 规则（546 条默认启用，166 条可自动修复），含数据流 taint 分析
- 45 种形式化图表查询（who-calls、change-impact、sequence 等），每行结果带 file:line 出处
- 四种接入形态：CLI、LSP 服务器、MCP 服务器、RAD Studio 13 插件
- 双向字段仓库：Firebird 数据库/DDL 与表单字段属性互转

## 适用场景

- 让 AI 助手通过 MCP 查询调用关系与变更影响，替代全局搜索
- 在 VS Code 或 RAD Studio 中对 Delphi 代码做 lint 与实时诊断
- 重构 Delphi 项目：重命名、提取方法/接口、清理 uses 子句
- 维护表单字段与数据库 schema 的一致性仓库

## 场景标签

 · 领域:开发者工具/静态分析

## 证据(README 行号)

> L18: **Code intelligence for Delphi: explains, checks, documents and refactors your projects.**
> L20: Pure Object Pascal at runtime -- no Python, Node, or Rust. No cloud AI.
> L22: **Use it as:** CLI tool &middot; LSP server (Zed / VS Code) &middot; MCP server (Claude / Cursor) &middot; RAD Stud

## 星数曲线

```mermaid
xychart-beta
    title "Alexl-git/Delphi-RAG-Lint 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-26"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-27 23 → 2026-12-26 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d0625c38b583` · [字段定义](../../DATASET.md)*
