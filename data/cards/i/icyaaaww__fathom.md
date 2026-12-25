# icyaaaww/fathom

⭐ 5 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/icyaaaww/fathom) · 个人维护 · 中文 README

**为编码 Agent 提供确定性代码上下文编译与爆炸半径门禁**

单一 Rust 二进制工具，基于 Tree-sitter 构建代码图谱，跨 HTTP/SQL/ENV 边界与 Git 历史编译最小 token 预算的上下文，供 Claude Code、Cursor 等编码 Agent 通过 MCP 调用；提供 compile_context、blast_radius、guard_diff 等工具，并可通过 Claude Code Hooks 在编辑前后主动注入风险提示与 Graph-Diff 检查漏改。支持 LCOV 运行时覆盖率融合做受影响测试切片，附 fathom viz 单文件 HTML 图谱浏览器。安装方式为 cargo install 或 npx。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨语言边界（HTTP/SQL/ENV）的上下文编译与 token 预算控制
- Graph-Diff 守卫检测漏改的共变文件与契约漂移
- MCP 工具集（compile_context/blast_radius/affected_tests 等 6 个）
- Claude Code PreToolUse/PostToolUse Hooks 一键安装

## 适用场景

- 让编码 Agent 在改动前获知影响范围与关联文件
- CI 中拦截破坏 HTTP/SQL 契约的提交
- 按静态图与运行时覆盖率切片需运行的测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **Deterministic Codebase Context Compiler & Blast-Radius Gatekeeper for Coding Agents.**
> L66: ### Claude Code / Cursor MCP (`mcpServers`)

## 星数曲线

```mermaid
xychart-beta
    title "icyaaaww/fathom 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-09 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1a1447dcf195` · [字段定义](../../DATASET.md)*
