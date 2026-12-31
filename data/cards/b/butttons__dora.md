# butttons/dora

⭐ 116 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/butttons/dora) · [官网](https://dora-cli.dev) · 个人维护

**帮 AI 编码代理导航代码库的图查询 CLI，替代 grep/find**

用 Blood 编写的零配置代码库图与查询 CLI，发布为约 2 MB 独立二进制，内置 10 种语言的符号提取与导入解析器（TypeScript/JavaScript、Rust、Go、Python、Kotlin、Swift、Astro、SQL、Markdown 等），提供 map/ls/inspect/impact/path/health 等命令，输出 JSON 或文本，使用 `~/.cache/dora` 二进制缓存。面向 AI 编码代理提供 SKILL.md 接入指引，并支持通过 MCP over stdio 暴露 7 个工具。安装方式包括脚本安装、预编译二进制下载与源码构建（需 Blood 0.0.19+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 10 种语言的符号提取与导入解析器
- 以 MCP over stdio 向代理暴露 map/ls/inspect/refs/impact/path/health 工具
- 提供 v2 命令兼容别名与 `--json` 输出
- 独立约 2 MB 二进制，含原子磁盘缓存

## 适用场景

- 让 Claude Code 等 AI 代理快速了解代码库结构（入口、依赖、hub）
- 分析一次改动的影响范围（impact/path）
- 检查代码库的死代码、循环依赖与 unresolved 符号

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L80: See SKILL.md for concise instructions to give coding agents (`~/.claude/skills/dora/SKILL.md` or equivalent).
> L85: claude mcp add --transport stdio dora -- dora mcp
> L88: Exposed MCP tools: `map`, `ls`, `inspect`, `refs`, `impact`, `path`, `health`.

## 星数曲线

```mermaid
xychart-beta
    title "butttons/dora 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-07", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 108 --> 117
    line [109, 110, 111, 112, 116]
```

2026-12-01 109 → 2026-12-31 116（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ac7111295ef1` · [字段定义](../../DATASET.md)*
