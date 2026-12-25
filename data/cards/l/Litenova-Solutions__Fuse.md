# Litenova-Solutions/Fuse

⭐ 38 · C# · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Litenova-Solutions/Fuse) · [官网](https://fuse.codes) · 组织维护

**为 AI 编码代理加速 .NET/前端构建测试与验证的后台引擎**

以单仓库一个后台引擎的形式保持 .NET 解决方案、前端包、符号图与工作区资源常驻，编辑后向编码代理报告：自 HEAD 引入的错误（C#/TypeScript/Svelte/ESLint）、跨栈 API 契约破坏、受影响的测试结果与符号/文档/迁移位置。通过 `fuse init` 向 Claude Code、Cursor 等工具注册 hooks 或 MCP 服务器集成，另提供计划编译与 swarm DAG 执行、验证、合并落盘的命令集。限制：非完整构建，不执行自定义 MSBuild 目标与浏览器套件；内存占用随物理 RAM 上调至 32 GB 上限。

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

- 按 HEAD 差量报告本次编辑引入的错误与受影响测试，不重跑无关内容
- 12 工具 MCP 服务器与多 harness hooks 集成（Claude Code/Cursor/Gemini CLI 等）
- 计划编译为无冲突波次，swarm 在受管 worktree 上执行 DAG 并三方合并验证
- 符号搜索、调用者展开与多跳路径查询无需完整编译

## 适用场景

- 让编码代理在每次编辑后只看到自己引入的错误
- 多个并行子代理同时改代码时避免构建争锁与内存耗尽
- 跨 C# 后端与 TypeScript 前端保持 API 契约同步
- 通过 plan/swarm 命令将任务拆分给多个代理工作树执行

## 场景标签

 · 领域:开发者工具/构建与测试基础设施

## 证据(README 行号)

> L9: Fuse is a warm workspace, verification, code-intelligence and swarm engine for AI coding agents across .NET, TypeScr
> L20: Run `fuse init` once. After that, the harness your agent runs in (Claude Code, Cursor, Codex, Gemini CLI, GitHub Co

## 星数曲线

```mermaid
xychart-beta
    title "Litenova-Solutions/Fuse 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-26 37 → 2026-12-25 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a07b79064a10` · [字段定义](../../DATASET.md)*
