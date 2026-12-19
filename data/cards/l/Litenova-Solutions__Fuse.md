# Litenova-Solutions/Fuse

⭐ 38 · C# · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Litenova-Solutions/Fuse) · [官网](https://fuse.codes) · 组织维护

**为 AI 编码代理加速 .NET/前端构建与测试回路**

以 .NET 全局工具形式分发的 CLI：在仓库内以每个仓库一个后台引擎保持解决方案与前端包常驻内存，编辑后向代理报告自 HEAD 起新引入的 C#/TypeScript/Svelte/ESLint 错误、跨栈 API 合同破坏与受影响测试。通过 fuse init 向 Claude Code、Cursor 等代理运行环境注册 hooks 或 MCP server 集成；限制包括常驻内存开销、首次跨项目检查较慢，且不执行自定义 MSBuild 目标与浏览器套件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- subtract-at-HEAD 机制：只报告本次编辑引入的错误
- shadow-copy 方式运行受影响的 .NET 测试，配合 warm Vitest 重跑前端用例
- fuse init 自动检测并注册 8 类代理运行环境的 hooks，或提供 12 工具 MCP server
- 计划/集群机制：wave 编排、worktree 池、内存中三路合并验证与 landing

## 适用场景

- 让 Claude Code 等代理在编辑后只看到自己引入的编译错误
- 多个并行子代理共享一个构建引擎，避免文件锁与内存争用
- ASP.NET Core 端点变更后检查 OpenAPI 文档与生成的 TypeScript 客户端是否过期

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Fuse gives AI coding agents a faster full-stack build, test and swarm loop across .NET, TypeScript and Svelte reposi
> L19: Run `fuse init` once. After that, the harness your agent runs in (Claude Code, Cursor, Codex, Gemini CLI, GitHub Co

## 星数曲线

```mermaid
xychart-beta
    title "Litenova-Solutions/Fuse 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-09", "2026-12-19"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-20 37 → 2026-12-19 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `65f7e56a23b4` · [字段定义](../../DATASET.md)*
