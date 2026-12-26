# vakandi/opencode-rust

⭐ 23 · Rust · MIT · 推送 2026-10-30 · [GitHub](https://github.com/vakandi/opencode-rust) · [官网](https://vakandi.github.io/opencode-rust/) · 个人维护

**Rust 实现的开源 AI 编码 agent：CLI/TUI/HTTP 服务器**

OpenCode 的 Rust 实现，提供 TUI、单次运行的 `run` 命令和 HTTP/SSE 服务器三种使用面，统一入口为 `opr` 命令。支持会话管理（创建/续接/分叉/导入导出）、22 个内置工具、MCP stdio+HTTP、LSP 和 TypeScript 插件桥接，会话历史落 SQLite 并做 LRU+TTL 状态淘汰，README 声明无需容器运行时与 Docker。安装通过 npm 预编译二进制、Homebrew 或源码构建；运行需 Node 18+ 与 provider API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、TUI、HTTP 服务器三种交互面，统一 `opr` 入口
- 22 个内置工具加 MCP 动态工具注册到同一 ToolRegistry
- 会话历史存 SQLite，实例状态按配置哈希池化并 LRU+TTL 淘汰
- TypeScript 插件桥接（Node 子进程）与 LSP 支持

## 适用场景

- 在终端里用 TUI 与 AI agent 协作修改代码
- 通过 `opr run` 单条提示驱动 agent 完成仓库检查类任务
- 以 HTTP 服务器形式为其他工具暴露本地 agent 能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13:  A Rust implementation of OpenCode — CLI, TUI and HTTP server for
> L14:  local AI agents. Sessions, tool execution, MCP, LSP and a TypeScript plugin bridge, with no
> L213: - **Providers** — multi-provider with routing, reasoning-effort control, streaming tool calls

## 星数曲线

```mermaid
xychart-beta
    title "vakandi/opencode-rust 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-21", "2026-12-26"]
    y-axis "stars" 14 --> 24
    line [15, 16, 17, 18, 19, 20, 21, 22, 23, 23]
```

2026-11-27 15 → 2026-12-26 23（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `6da18af7fd8e` · [字段定义](../../DATASET.md)*
