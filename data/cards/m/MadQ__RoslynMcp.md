# MadQ/RoslynMcp

⭐ 30 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/MadQ/RoslynMcp) · 个人维护

**给 AI 编码代理提供 Roslyn 编译器级 C# 代码理解的 MCP 服务器**

基于 Roslyn 的 Model Context Protocol 服务器，维护进程内的实时 Roslyn 编译，随文件变化增量更新，向 AI 编码代理提供类型解析、跨文件引用查找、语义重命名、诊断与重构等 54 个公开工具（另含 1 个 debug 工具）。相比文本/正则匹配，它按符号语义定位调用点、按方法粒度读取源码以节省 token，重构与修复 diff 先预览再写入。通过 NuGet dotnet tool、release 压缩包或源码构建三种方式分发，带 setup 命令自动写入客户端配置。处于 beta 阶段，包标识曾因 NuGet 重名而更名。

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

- 55 个 MCP 工具：发现/导航/读码/编辑等分类，基于 Roslyn 语义模型
- roslyn_get_member_body 按方法粒度返回源码，README 称可节省 token
- 语义重命名与 Roslyn 官方重构/代码修复器的 headless 预览-应用流程
- madq-roslynmcp setup 自动检测并写入 MCP 客户端配置

## 适用场景

- 让 Claude Code/Copilot 等 agent 对 C# 项目做语义级查找引用与重命名
- 减少 agent 读整文件造成的 token 消耗
- 让 agent 无 headless 调用 Roslyn 重构与代码修复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: RoslynMcp is a Model Context Protocol server that gives AI coding agents real Roslyn compiler semantics: type resol
> L20: Works with any MCP-compatible client: Claude Code, GitHub Copilot, Claude Desktop, Cline, Cursor, Windsurf, Roo Cod

## 星数曲线

```mermaid
xychart-beta
    title "MadQ/RoslynMcp 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-24", "2027-01-02"]
    y-axis "stars" 23 --> 31
    line [24, 25, 26, 27, 28, 29, 30, 30]
```

2026-12-04 24 → 2027-01-02 30（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `58b21764b482` · [字段定义](../../DATASET.md)*
