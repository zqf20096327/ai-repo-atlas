# cortesi/ruskel

⭐ 31 · Rust · MIT · 推送 2026-11-30 · [GitHub](https://github.com/cortesi/ruskel) · 个人维护

**命令行生成 Rust crate 公共 API 骨架供 LLM 与开发者使用**

Ruskel 从 Rust crate 中提取语法正确的公共 API 骨架：保留文档注释、剥离实现体，本地不存在的 crate 自动从 crates.io 拉取。支持 --search 按名称/文档/签名域过滤、--list 列出条目目录、语法高亮、feature flags 与版本指定，并维护独立的 rustdoc 构建缓存（默认上限 20 GB）。可作为 MCP 服务器供 Codex CLI、Claude Code 等编码 agent 调用，另提供 ruskel-snapshot 生成工作区 API 快照及 libruskel 库。运行依赖 Rust nightly 工具链与 rust-docs-json 组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成保留文档、剥离实现的语法合法 Rust API 骨架
- 可运行为 MCP 服务器，暴露单一 ruskel 工具供编码 agent 调用
- ruskel-snapshot 生成工作区 API 快照并支持 Git hooks 与 CI 检查
- 专用 rustdoc 构建缓存，支持容量限制与维护清理

## 适用场景

- 在命令行快速查阅 Rust 文档（含 std/core/alloc 标准库）
- 把 crate 公共 API 导出为单文件供 LLM 上下文使用
- 为编码 agent 配置 MCP 工具以查询 Rust API
- 用快照对工作区 API 变更做代码审查

## 场景标签

 · 领域:开发者工具/文档

## 证据(README 行号)

> L15: - Exporting a crate's public API as a single file for LLMs and other tools.
> L202: Ruskel can run as a Model Context Protocol (MCP) server for coding agents.
> L229: For Codex CLI, Claude Code, or other coding agents:

## 星数曲线

```mermaid
xychart-beta
    title "cortesi/ruskel 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-21", "2026-12-24"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-25 30 → 2026-12-24 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `59e974275ce3` · [字段定义](../../DATASET.md)*
