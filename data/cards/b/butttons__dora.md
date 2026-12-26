# butttons/dora

⭐ 110 · MIT · 推送 2026-12-25 · [GitHub](https://github.com/butttons/dora) · [官网](https://dora-cli.dev) · 个人维护

**面向 AI 编码代理的代码库图谱与查询 CLI**

零配置的代码库结构图与查询命令行工具，以约 1.9 MB 独立二进制分发，内置 10 种语言解析与 monorepo 依赖解析器（TS/JS、Rust、Go、Python），提供 map/ls/inspect/refs/impact/path/health 等子命令，支持 JSON 输出与二进制磁盘缓存。提供 SKILL.md 供编码代理使用，并可通过 stdio 以 MCP 方式接入（如 Claude Code），grep/find/glob 的替代定位。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 独立 ~1.9 MB 二进制，10 种内置语言解析器与 monorepo 依赖解析
- MCP over stdio 接入，向代理暴露 7 个工具
- --diff/--base 支持 git diff 范围的 impact 分析
- 二进制磁盘缓存，macOS arm64 热缓存下毫秒级查询

## 适用场景

- 让 Claude Code 等编码代理快速定位符号与依赖
- 在 monorepo 中查询文件/符号的定义、引用与影响范围
- 做死代码、循环依赖与代码异味检查

## 场景标签

 · 领域:开发者工具/代码智能

## 证据(README 行号)

> L80: See SKILL.md for concise instructions to give coding agents (`~/.claude/skills/dora/SKILL.md` or equivalent).
> L85: claude mcp add --transport stdio dora -- dora mcp

## 星数曲线

```mermaid
xychart-beta
    title "butttons/dora 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-26"]
    y-axis "stars" 108 --> 111
    line [109, 110, 110]
```

2026-11-27 109 → 2026-12-26 110（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `054a1a1843a0` · [字段定义](../../DATASET.md)*
