# symfony/ai-mate

⭐ 47 · PHP · MIT · 推送 2026-11-22 · [GitHub](https://github.com/symfony/ai-mate) · [官网](https://symfony.com/packages/ai-mate) · 组织维护

**给 Symfony 项目的编码 Agent 暴露项目感知开发工具的 CLI**

Mate 是 Symfony AI 的组件之一，提供命令行工具 vendor/bin/mate，向编码 Agent（Claude Code、Codex、Cursor 等）和开发者暴露项目感知的开发工具与资源。Agent 按需通过 --help/tools:inspect 读取工具 schema，支持工具列表/调用、资源读取、技能安装与校验，并可用 --format=json 输出机器可读结果。随包附带 Composer 插件，在 composer install/update 后自动刷新扩展发现。定位为开发工具，不用于生产，向后兼容承诺仅覆盖 CLI 接口、工具/资源定义与扩展点。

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

- 向编码 Agent 暴露项目感知的工具与资源，支持按需读取 schema
- tools/resources/debug/skills 命令支持 --format=json 机器可读输出
- 附带 ai-mate-composer-plugin 自动刷新扩展发现
- 提供 #[MateTool]/#[MateResource] 等扩展点供自定义

## 适用场景

- 让 Claude Code/Cursor 等编码 Agent 调用 Symfony 项目专有开发工具
- 在 CLI 中查看与读取 Symfony profiler 数据资源
- 安装与校验社区扩展的 Mate 技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: The Mate component provides a command-line assistant (`vendor/bin/mate`) that exposes
> L4: project-aware development tools to coding agents (Claude Code, Codex, Cursor, …) and
> L6: via `--help`/`tools:inspect` instead of being loaded up front. This is a development tool,

## 星数曲线

```mermaid
xychart-beta
    title "symfony/ai-mate 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-26", "2026-12-01"]
    y-axis "stars" 41 --> 48
    line [42, 43, 42, 44, 46, 47, 47]
```

2026-10-29 42 → 2026-12-01 47（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `682df9b9d8a1` · [字段定义](../../DATASET.md)*
