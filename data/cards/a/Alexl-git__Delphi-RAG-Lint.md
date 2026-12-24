# Alexl-git/Delphi-RAG-Lint

⭐ 24 · Pascal · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Alexl-git/Delphi-RAG-Lint) · [官网](https://www.delphi-rag-lint.com) · 个人维护

**给 Delphi 开发者与 AI 助手提供代码索引、lint 与重构查询**

面向 RAD Studio、VS Code/Zed 与 AI 助手的 Delphi 代码索引、linter 与重构工具，当前版本含 631 条 lint 规则（490 条默认启用，161 条可自动修复）。基于 tree-sitter-delphi13 构建符号索引，支持 CLI、LSP、MCP 服务器与 RAD Studio 插件四种形态，可输出 45 类代码关系图表（调用、依赖、变更影响等）。运行时纯 Object Pascal，无 Python/Node/Rust，无云端 AI；README 声明为 Alpha 阶段，不建议无人值守/生产使用，文档主体已迁移至官网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 631 条 lint 规则，161 条自动修复
- CLI / LSP / MCP 服务器 / RAD Studio 13 插件四种使用形态
- 45 类基于索引事实的代码问题与图表（change-impact、deps、butterfly 等）
- 运行时纯 Object Pascal，无云 AI 依赖

## 适用场景

- 让 Claude/Cursor 等 AI 助手通过 MCP 查询调用关系而非 grep 全文
- 在 RAD Studio 内查看实时编译诊断与代码图
- 分析符号调用方、变更影响与架构依赖
- 批量检查与自动修复 Delphi 代码风格问题

## 场景标签

 · 领域:开发者工具/静态分析

## 证据(README 行号)

> L20: A Delphi code index + linter + refactorer (current release 1.70.0-alpha: 631 lint rules, 490 on by default, 161 aut
> L23: **Use it as:** CLI tool &middot; LSP server (Zed / VS Code) &middot; MCP server (Claude / Cursor) &middot; RAD Stud
> L25: **Driving it from an AI agent? See docs/AI-USAGE.md** -- copy-paste instructions so your AI uses drag-lint over CLI

## 星数曲线

```mermaid
xychart-beta
    title "Alexl-git/Delphi-RAG-Lint 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-09", "2026-12-24"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-25 22 → 2026-12-24 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `962d7062795e` · [字段定义](../../DATASET.md)*
