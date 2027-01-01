# Alexl-git/Delphi-RAG-Lint

⭐ 27 · Pascal · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Alexl-git/Delphi-RAG-Lint) · [官网](https://www.delphi-rag-lint.com) · 个人维护

**Delphi 代码索引/检查/重构工具，供 IDE 与 AI 助手查询**

面向 Delphi/Pascal 项目的代码智能工具：维护代码索引（796 条 lint 规则、468 条默认启用、166 条可自动修复），提供符号解释、调用图、变更影响分析、SQL/DFM 检查、文档生成、重命名与组件转换等重构能力，另有双向字段仓库。可作 CLI、LSP 服务器（Zed/VS Code）、MCP 服务器（Claude/Cursor）及 RAD Studio 13 插件运行。运行时为纯 Object Pascal，无 Python/Node/Rust 依赖，无云端 AI。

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

- 796 条 lint 规则，其中 166 条支持自动修复
- 45+ 种形式化图表查询（调用图、变更影响、架构图等），每行结果带 file:line 出处
- CLI / LSP / MCP / RAD Studio 插件四种接入方式
- 双向字段仓库：Firebird 数据库、DDL、表单与 Delphi 单元之间同步字段元数据

## 适用场景

- 在 VS Code/RAD Studio 中对 Delphi 项目做静态检查与重构
- 让 Claude/Cursor 等 AI 助手通过 MCP 查询代码索引而非全文搜索
- 从 Firebird 数据库生成字段仓库并回写 DDL 或 ORM 单元
- 生成项目静态文档站点与调用关系图表

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L18: **Code intelligence for Delphi: explains, checks, documents and refactors your projects.**
> L22: **Use it as:** CLI tool &middot; LSP server (Zed / VS Code) &middot; MCP server (Claude / Cursor) &middot; RAD Stud
> L194: drag-lint is not a model: every chart comes from a formal call, and every row in

## 星数曲线

```mermaid
xychart-beta
    title "Alexl-git/Delphi-RAG-Lint 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22 --> 28
    line [23, 24, 27, 27]
```

2026-12-02 23 → 2027-01-01 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `71b3b82e75f0` · [字段定义](../../DATASET.md)*
