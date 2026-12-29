# Neftedollar/FsLangMCP

⭐ 41 · F# · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Neftedollar/FsLangMCP) · [官网](https://neftedollar.com/FsLangMCP/) · 个人维护

**给 AI 编码代理提供 F# 编译器语义的本地 MCP 服务器**

FsLangMCP 是一个本地 MCP 服务器，通过 FCS（进程内编译器）与 FSAC（LSP）解析符号，为 Claude Code、Codex、Cursor、GitHub Copilot 等 MCP 客户端提供跨项目语义搜索、类型检查与重命名预览能力。提供 35 个工具，分 8 组：导航/理解、诊断/修复、重构预览、评审/清理、分析器、NuGet/类型、精确位置助手与元信息。安装为 .NET 全局工具，要求 .NET SDK 10+，通过 `--bootstrap-tools` 安装固定版本的 FSAC、ProjInfo、Fantomas 运行时工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35 个 MCP 工具（8 组）：语义搜索 find、类型检查 check、重命名预览、诊断解释与修复
- 基于真实编译器（FCS 进程内 + FSAC LSP）解析符号，覆盖跨项目引用、别名 open、遮蔽绑定
- dotnet tool 全局工具安装，--bootstrap-tools 引导固定版本的 FSAC/ProjInfo/Fantomas
- 内置 Workstation + Concurrent GC 运行时配置，支持环境变量覆盖 GC 选项

## 适用场景

- 让编码代理做跨项目符号追踪，替代文本搜索的误匹配
- 编辑后立即让代理类型检查当前改动
- 重命名前预览全量影响范围而不写文件
- 扫描死代码、公共 API 面与 .fsi 签名漂移

## 场景标签

 · 领域:开发者工具/编程语言工具链

## 证据(README 行号)

> L3: **Give your agent the F# compiler.** Trace a symbol across projects, type-check an edit, or preview a rename before 
> L20: Text search misses the semantics F# depends on — partial application, aliased `open`s, shadowed bindings, cross-pro
> L26: **Prerequisites:** .NET SDK 10 or later on PATH. Install FsLangMCP as a .NET global tool.

## 星数曲线

```mermaid
xychart-beta
    title "Neftedollar/FsLangMCP 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-21", "2026-12-28", "2026-12-29"]
    y-axis "stars" 36 --> 42
    line [37, 38, 39, 40, 41, 41]
```

2026-11-30 37 → 2026-12-29 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e6a33b31c6ad` · [字段定义](../../DATASET.md)*
