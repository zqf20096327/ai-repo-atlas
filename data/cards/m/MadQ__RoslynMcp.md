# MadQ/RoslynMcp

⭐ 30 · C# · MIT · 推送 2026-12-20 · [GitHub](https://github.com/MadQ/RoslynMcp) · 个人维护

**给 AI 编码代理提供 C# 编译器级语义理解的 MCP 服务器**

基于 Roslyn 的 Model Context Protocol 服务器，为 AI 编码代理提供 52 个工具（51 公开 + 1 调试），覆盖语义查找引用、跨文件重命名、重构、诊断与代码修复、方法级源码读取等。工具在进程内维护实时 Roslyn 编译，随文件变更增量更新。安装方式含 NuGet .NET 工具（需 .NET 10/11 SDK）、Release 二进制下载与源码构建，附带 setup 命令自动写入 MCP 客户端配置。当前处于 Beta 阶段，pre-1.0 包名曾更名以避开 NuGet 同名包。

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

- 52 个 MCP 工具：语义引用查找、重命名、重构、诊断修复
- 进程内增量 Roslyn 编译，返回单方法源码以节省 token
- madq-roslynmcp setup 自动检测并写入 MCP 客户端配置
- 为 Claude Code / Copilot CLI 安装工具使用提醒 hook

## 适用场景

- 让 AI 代理对 C# 解决方案做语义级查找引用与重命名
- 代理按方法粒度读取代码而非整文件，降低 token 消耗
- 用 Roslyn 自带 fixer 修复诊断并执行 VS 风格重构
- 在代理内无 MSBuild 派生的进程内构建校验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: RoslynMcp is a Model Context Protocol server that gives AI coding agents real Roslyn compiler semantics: type resol
> L20: Works with any MCP-compatible client: Claude Code, GitHub Copilot, Claude Desktop, Cline, Cursor, Windsurf, Roo Cod

## 星数曲线

```mermaid
xychart-beta
    title "MadQ/RoslynMcp 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 23 --> 31
    line [24, 25, 26, 27, 28, 29, 30, 30]
```

2026-11-26 24 → 2026-12-25 30（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c0716e5d3ecb` · [字段定义](../../DATASET.md)*
