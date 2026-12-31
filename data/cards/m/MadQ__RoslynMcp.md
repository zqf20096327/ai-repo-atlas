# MadQ/RoslynMcp

⭐ 30 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/MadQ/RoslynMcp) · 个人维护

**给 AI 编码代理提供 C# 编译器级代码理解的 MCP 服务器**

基于 Roslyn 编译器的 Model Context Protocol 服务器，为 AI 编码代理提供类型解析、跨文件引用查找、语义重命名、诊断和重构等 55 个 MCP 工具（54 公开 + 1 调试）。通过在进程内维护实时增量更新的 Roslyn 编译，替代 grep/正则文本匹配方式，实现按符号（含继承多态）查找引用、只读单个方法体以节省 token、运行 Roslyn 自带的 code fixer 与重构。以 .NET 全局工具（NuGet）、发布压缩包或源码构建三种方式分发，当前为 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 55 个 MCP 工具，基于 Roslyn 语义模型而非文本匹配
- roslyn_get_member_body 只返回单个方法源码以减少 token 消耗
- 语义重命名与 Roslyn 原生重构/代码修复（预览 diff 后应用）
- setup 命令自动检测已安装的 MCP 客户端并写入配置

## 适用场景

- 让 AI 代理对 C# 解决方案做跨文件符号引用查找与语义重命名
- 代理读取代码时按方法体粒度获取源码以节省 token
- 通过代理执行 Roslyn 原生重构与诊断修复
- 在 Claude Code、Copilot 等 MCP 客户端中接入编译器级代码智能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: RoslynMcp is a Model Context Protocol server that gives AI coding agents real Roslyn compiler semantics: type resol
> L20: Works with any MCP-compatible client: Claude Code, GitHub Copilot, Claude Desktop, Cline, Cursor, Windsurf, Roo Cod

## 星数曲线

```mermaid
xychart-beta
    title "MadQ/RoslynMcp 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-24", "2026-12-31"]
    y-axis "stars" 23 --> 31
    line [24, 25, 26, 27, 28, 29, 30, 30]
```

2026-12-02 24 → 2026-12-31 30（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `73ec17777a26` · [字段定义](../../DATASET.md)*
