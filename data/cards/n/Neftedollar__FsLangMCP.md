# Neftedollar/FsLangMCP

⭐ 41 · F# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Neftedollar/FsLangMCP) · [官网](https://neftedollar.com/FsLangMCP/) · 个人维护

**为 AI 编码代理提供 F# 编译器语义的本地 MCP 服务器**

本地 MCP 服务器，通过 FCS（进程内）与 FSAC LSP 将 F# 编译器语义暴露给编码代理，共 35 个工具、分 8 组：跨项目符号查找、类型检查（clean/errors/unknown 判定）、重命名影响预览、编译顺序诊断、死代码清单、公共 API 输出、分析器诊断与 NuGet 程序集类型枚举等。所有写操作类工具（重命名/移动文件）只返回预览不落盘。要求 .NET SDK 10+，以 .NET 全局工具安装，bootstrap 会按固定版本安装 FSAC、ProjInfo、Fantomas 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35 个工具分 8 组，基于真实 F# 编译器（FCS + FSAC LSP）做符号解析
- check 工具对类型检查给出 clean/errors/unknown 三态判定与 typed blockingReason
- fcs_rename_preview / fcs_refactor_impact 提供不写盘的重命名与影响面预览
- 覆盖编译顺序诊断、死代码、签名漂移、NuGet 程序集类型枚举等场景

## 适用场景

- 让编码代理回答'这个符号在哪些项目中被使用'类跨项目问题
- 代理编辑 F# 代码后立即做语义类型检查
- 重构前预览重命名影响面与测试覆盖
- 扫描项目中的死代码与 AST 级评审点

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Give your agent the F# compiler.** Trace a symbol across projects, type-check an edit, or preview a rename before 
> L20: Text search misses the semantics F# depends on — partial application, aliased `open`s, shadowed bindings, cross-pro
> L34: dotnet tool install -g FsLangMcp

## 星数曲线

```mermaid
xychart-beta
    title "Neftedollar/FsLangMCP 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-21", "2026-12-28", "2027-01-02"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-12-04 39 → 2027-01-02 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `da833297fd40` · [字段定义](../../DATASET.md)*
