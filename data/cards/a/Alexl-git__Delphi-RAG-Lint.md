# Alexl-git/Delphi-RAG-Lint

⭐ 24 · Pascal · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Alexl-git/Delphi-RAG-Lint) · [官网](https://www.delphi-rag-lint.com) · 个人维护

**Delphi 代码索引+静态检查工具，供 IDE 与 AI 助手查询**

用 Object Pascal 编写的 Delphi 代码索引、静态检查与重构工具：构建符号索引并提供 741 条 lint 规则（默认启用 544 条，166 条可自动修复），支持 CLI、LSP（Zed/VS Code）、MCP 服务器（Claude/Cursor）与 RAD Studio 插件四种使用方式。提供 45 种形式化代码问题查询（调用者、变更影响、依赖矩阵、序列图等），图表生成依赖可选的 Graphviz。运行时无 Python/Node/Rust 依赖，无云端 AI 调用，AI 助手通过 MCP 或 CLI 查询索引而非全文搜索。索引文件为内部格式，版本间可能变化。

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

- 741 条 lint 规则，166 条支持自动修复
- CLI/LSP/MCP/RAD Studio 插件四种接入方式
- 45 种形式化代码问题查询，输出带 file:line 的可点击图表
- 进程外编译产生实时诊断，IDE 不冻结

## 适用场景

- 让 AI 助手通过 MCP 查询 Delphi 代码符号与调用关系
- 在 VS Code/Zed 中获得 Delphi 代码诊断与跳转
- 分析 Delphi 项目的架构、依赖与变更影响
- 批量检查与自动修复 Delphi 代码风格问题

## 场景标签

 · 领域:开发者工具/静态分析

## 证据(README 行号)

> L18: A Delphi code index + linter + refactorer (741 lint rules, 544 on by default, 166 auto-fixable) that AI assistants 
> L21: **Use it as:** CLI tool &middot; LSP server (Zed / VS Code) &middot; MCP server (Claude / Cursor) &middot; RAD Stud
> L19: Pure Object Pascal at runtime -- no Python, Node, or Rust. No cloud AI.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fbbcc44ac78e` · [字段定义](../../DATASET.md)*
