# Neftedollar/FsLangMCP

⭐ 39 · F# · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Neftedollar/FsLangMCP) · 个人维护

**为 AI 编码代理提供 F# 语义级编译器智能的 MCP 服务器**

FsLangMCP 是一个 MCP 服务器，通过进程内 FCS（F# Compiler Service）与 FSAC LSP，为 Claude Code、Cursor、Copilot、Codex 等编码代理提供基于真实编译器的 F# 语义工具，共 35 个工具分 8 组，覆盖跨项目符号查找、编译检查、类型解析、语义重命名预览、死代码清单、诊断解释、项目概览、NuGet 程序集类型枚举等。安装方式为 dotnet 全局工具，前置要求 .NET SDK 10+，通过 --bootstrap-tools 安装匹配版本的 FSAC、ProjInfo、Fantomas。A/B 测试报告称可降低代理回退到 grep 的比例。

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

- 35 个 MCP 工具分 8 组：find/check、导航理解、诊断修复、重构预览、审查清理、分析器、NuGet 类型、精确位置辅助
- 基于 FCS 进程内编译与 FSAC LSP 双通道，check 返回 clean/errors/unknown 类型化判定
- 重构影响预览（blast-radius）与语义重命名预览，不写入磁盘
- 内置 Workstation GC + Concurrent GC 配置，支持并行代理使用的项目路径隔离缓存

## 适用场景

- 让 AI 编码代理对 F# 项目做跨项目语义查找与编译验证
- 在重构前预览符号重命名与影响的测试/公共 API 范围
- 为代理解释编译器诊断代码并建议修复与 open 指令
- 扫描死代码与 API 签名漂移用于代码审查清理

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: # FsLangMCP — semantic F# for your AI coding agent
> L20: Text search misses the semantics F# depends on — partial application, aliased `open`s, shadowed bindings, cross-pro
> L41: Add to your MCP client config:

## 星数曲线

```mermaid
xychart-beta
    title "Neftedollar/FsLangMCP 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-14", "2026-11-15", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 31 --> 40
    line [32, 34, 35, 36, 37, 38, 39, 39]
```

2026-11-07 32 → 2026-12-07 39（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `18202a23ae7c` · [字段定义](../../DATASET.md)*
