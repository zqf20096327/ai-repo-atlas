# Litenova-Solutions/Fuse

⭐ 38 · C# · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Litenova-Solutions/Fuse) · [官网](https://fuse.codes) · 组织维护

**为 AI 编码 agent 提供更快的 .NET 构建与测试回路**

Fuse 面向使用 AI 编码 agent 的 .NET 开发者：它把解决方案常驻后台引擎，编辑后只报告本次引入的编译错误并只运行受影响的测试，README 给出的中位数据称比 dotnet build 快 3.4x–16.9x。通过 `fuse init` 向 Claude Code、Cursor、Codex 等环境注册 hooks，或以 MCP server 暴露工具；支持多 agent/git worktree 共享一个引擎以避免文件锁冲突。限制包括内存占用（闲置 338–698 MB）、仅检查 C#、部分场景仍需完整 build/test。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑后只报告引入的编译错误，跨项目列出受破坏的调用方
- 只运行受改动影响的测试，`.cs` 变更时无需重建
- 一条 `fuse init` 为 8 种 harness 自动注册集成（hooks/plugin/MCP）
- 多 agent 与 git worktree 共享一个引擎，输出被截短至 agent 所需

## 适用场景

- 让 Claude Code 等编码 agent 在 .NET 仓库中更快地自检编辑结果
- 多个子 agent 并行开发时避免文件锁冲突与重复构建
- 大型解决方案中只运行受改动影响的测试以缩短回路

## 场景标签

 · 领域:开发者工具/构建与测试加速

## 证据(README 行号)

> L9: Fuse gives AI coding agents a faster .NET build and test loop.
> L18: Run `fuse init` once. After that, the harness, the program your agent runs in (Claude Code, Cursor, Codex and other
> L128: |`fuse mcp`|Serves `fuse_check`, `fuse_test`, `fuse_build`, `fuse_inspect` and `fuse_refactor` over stdio to an MC

## 星数曲线

```mermaid
xychart-beta
    title "Litenova-Solutions/Fuse 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-09", "2026-12-12"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-13 37 → 2026-12-12 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b122a76aac08` · [字段定义](../../DATASET.md)*
