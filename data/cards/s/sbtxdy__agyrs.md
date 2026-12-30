# sbtxdy/agyrs

⭐ 11 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/sbtxdy/agyrs) · 个人维护 · 中文 README

**面向 AI 编码代理的 Rust 双引擎 MCP+CLI 工作台**

单一 Rust workspace 构建的 MCP + CLI 双引擎工具：code 引擎提供持久内存三元组/AST 索引、18 个 Tree-sitter 语法与 12 种符号大纲、1–50 文件原子 CAS 编辑、AST diff 影响分析、静态依赖图与工作区快照，零外部 rg/LSP/Node.js 依赖；shell 引擎仅限 Windows，为 Git Bash、PowerShell 7、Python、WSL 2 提供命令执行、后台作业管理与端口/文件锁诊断。面向使用 MCP 客户端或 CLI 的开发者，提供预编译二进制与源码构建两种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP + CLI 双引擎，零外部 rg/LSP/Node.js 依赖
- 18 个 Tree-sitter 语法的 Zero-LSP 符号大纲与依赖图
- 1–50 文件两阶段 CAS 原子编辑与回滚
- Windows 原生 shell 执行、后台作业与端口/文件锁诊断

## 适用场景

- 为 MCP 编码代理提供代码搜索、符号大纲与批量编辑工具
- 在不启动 LSP 的环境下做静态依赖分析与环检测
- 在 Windows 上以受控方式批量执行 shell 命令并审计日志
- 生成工作区快照用于会话启动上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: A high-performance Rust **dual-engine (MCP + CLI)** AI coding workbench built in a single unified workspace with ze
> L63: **Windows (PowerShell)** — verifies version alignment, builds & lock-safe hot-swaps both `agyrs.exe` and `agyrs-she

## 星数曲线

```mermaid
xychart-beta
    title "sbtxdy/agyrs 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-17", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3 --> 12
    line [4, 5, 6, 8, 10, 11, 11]
```

2026-12-03 4 → 2026-12-30 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `382309bb6e43` · [字段定义](../../DATASET.md)*
