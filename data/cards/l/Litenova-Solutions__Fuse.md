# Litenova-Solutions/Fuse

⭐ 39 · C# · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Litenova-Solutions/Fuse) · [官网](https://fuse.codes) · 组织维护

**给 AI 编码代理与编辑器加速 .NET 构建测试的共享引擎**

以每个仓库一个常驻守护进程（fuse-engine.dll）的形式，为 AI 编码代理与编辑器共享热缓存的 C# 解决方案、TypeScript/Svelte 包与符号图。提供 HEAD 差异化检查、原生 LSP 3.17 语言服务器、受影响影子拷贝测试、代码智能查询与多 worktree 并行 swarm。通过 hooks 或 MCP（12 个工具）接入各类代理，支持 Zed 扩展。限制：非常规 MSBuild 目标仍需完整构建，引擎常驻占用数百 MB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fuse check 仅报告 HEAD 以来引入的全栈错误
- fuse init 为多种代理注册 post-edit/pre-shell/stop hooks
- fuse mcp 提供 12 个 stdio MCP 工具
- 单引擎 PID 支持最多 64 个 git worktree 并行 swarm

## 适用场景

- 让 Claude Code/Cursor 等代理跳过冷构建直接获得增量检查
- 在 Zed 中用 LSP 共享同一引擎加速 C# 开发
- 只运行受本次编辑影响的测试子集

## 场景标签

 · 领域:开发者工具/构建与测试加速

## 证据(README 行号)

> L11: AI coding agents burn minutes repeating cold `dotnet build`, `tsc`, `eslint`, and `dotnet test` runs while standalo
> L40: `fuse init` wires `post-edit`, `pre-shell`, and `stop` hooks for Claude Code, Cursor, Codex, Gemini CLI, GitHub Cop

## 星数曲线

```mermaid
xychart-beta
    title "Litenova-Solutions/Fuse 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2027-01-01", "2027-01-02"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 39]
```

2026-12-04 37 → 2027-01-02 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3bf095f24ef2` · [字段定义](../../DATASET.md)*
