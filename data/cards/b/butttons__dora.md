# butttons/dora

⭐ 125 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/butttons/dora) · [官网](https://dora-cli.dev) · 个人维护

**给 AI agent 用的零配置代码库图谱查询 CLI**

以 Blood 语言编写的代码库图谱与查询 CLI，编译为约 2 MB 的独立二进制，内置 10 种语言的导入解析器（TypeScript/JavaScript、Rust、Go、Python、Kotlin、Swift、Blood、Astro、SQL、Markdown/MDX），缓存存放于 ~/.cache/dora。提供 map/ls/inspect/impact/path/health 等子命令，输出 JSON 或简洁文本。面向 AI 编码 agent 提供使用说明（SKILL.md）与 MCP over stdio 接入方式，暴露 7 个 MCP 工具。macOS ARM64 与 Linux x64/ARM64 提供脚本安装与预编译二进制，也可从源码构建（需 Blood 0.0.28+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 ~2 MB 独立二进制，无需 init/index 或 per-repo 数据库
- 10 种语言内置导入解析器与原子二进制缓存
- 通过 SKILL.md 与 MCP over stdio 供编码 agent 调用（7 个 MCP 工具）
- 支持 --diff/--base 基于 git 变更做影响分析

## 适用场景

- 让 AI 编码 agent 快速浏览代码库结构、入口与枢纽文件
- 查询符号定义、引用与影响范围
- 检查代码库的循环依赖、死代码等健康问题

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # dora v3
> L82: See SKILL.md for concise instructions to give coding agents (`~/.claude/skills/dora/SKILL.md` or equivalent).
> L87: claude mcp add --transport stdio dora -- dora mcp

## 星数曲线

```mermaid
xychart-beta
    title "butttons/dora 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 108 --> 123
    line [109, 110, 111, 112, 116, 122, 122]
```

2026-12-03 109 → 2027-01-02 122（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a08c00c27ffe` · [字段定义](../../DATASET.md)*
