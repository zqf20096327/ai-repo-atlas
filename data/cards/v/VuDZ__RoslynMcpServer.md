# VuDZ/RoslynMcpServer

⭐ 11 · C# · MIT · 推送 2026-11-28 · [GitHub](https://github.com/VuDZ/RoslynMcpServer) · 个人维护

**给 AI 编码代理提供 C# 语义分析能力的本地 MCP 服务器**

基于 Roslyn/MSBuild 的本地 MCP 服务器，加载 .NET 解决方案文件后向 MCP 客户端（Claude Code、Codex、Cursor、OpenCode 等）提供 55 个工具：定义/引用查找、调用图、语义重命名（带预览）、Roslyn code fixes、经 ILSpy 反编译 NuGet 依赖程序集、构建与测试运行、NuGet 审计等。工具输出针对代理上下文窗口做了截断与溢出游标处理，提供 lite 配置档（16 个核心工具）适配小模型。仅支持 C# 项目，非沙箱环境，完全本地运行、无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 个语义工具：find_usages/rename_symbol/get_call_graph/explore_assembly 等，按用途分组
- 反编译项目实际引用版本的 NuGet 程序集（集成 ILSpy）
- lite 配置档 16 个核心工具，会话中可动态启用更多工具组
- 构建/测试结果解析后返回，完整日志保留在服务器端

## 适用场景

- 让编码代理对 C# 代码做编译器级别的重命名而非文本替换
- 查看仓库中没有源码的 NuGet 依赖的实际行为
- 代理运行测试时只返回失败项与编译错误而非完整日志
- 不启动 IDE 的前提下让代理获得定义、实现、调用方等语义信息

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: RoslynMcpServer is a local MCP server for .NET solutions. It loads your `.sln`, `.slnx` or `.csproj` through MSBuild
> L81: The tools are built for an agent's context window. Long result lists are capped and continue through an overflow cu
> L85: **1. Download** the archive for your platform from Releases and extract it. The `self-contained` variant needs no .

## 星数曲线

```mermaid
xychart-beta
    title "VuDZ/RoslynMcpServer 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-03 11 → 2026-12-08 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `56f8f6d9919b` · [字段定义](../../DATASET.md)*
