# symfony/ai-mate

⭐ 47 · PHP · MIT · 推送 2026-12-26 · [GitHub](https://github.com/symfony/ai-mate) · [官网](https://symfony.com/packages/ai-mate) · 组织维护

**面向 Symfony 项目的 AI 开发助手 CLI，向编码 agent 暴露项目工具**

Symfony AI 的 Mate 组件：提供命令行助手 vendor/bin/mate，将项目感知的开发工具暴露给编码 agent（Claude Code、Codex、Cursor 等）与开发者。agent 直接运行 mate 命令，工具 schema 通过 --help/tools:inspect 按需读取而非预先加载。支持 tools/resources/skills/debug 命令族，可加 --format=json 输出机器可读结果，通过 mate init 向 AGENTS.md 写入托管配置块，Symfony Flex 项目可自动刷新扩展发现。声明为开发工具，不用于生产环境，向后兼容承诺范围较窄。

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

- 向编码 agent 暴露项目感知的 tools/resources/skills 命令
- mate init 向 AGENTS.md 写入托管配置块以接入 agent
- --format=json 提供机器可读输出
- 支持 #[MateTool]/#[MateResource] 扩展点与社区扩展生态

## 适用场景

- 让 Claude Code、Cursor 等编码 agent 调用 Symfony 项目内的调试工具
- 通过 CLI 读取与检查 Symfony profiler 数据
- 为团队项目安装可复用的 Mate 扩展与技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: The Mate component provides a command-line assistant (`vendor/bin/mate`) that exposes
> L4: project-aware development tools to coding agents (Claude Code, Codex, Cursor, …) and
> L6: via `--help`/`tools:inspect` instead of being loaded up front. This is a development tool,

## 星数曲线

```mermaid
xychart-beta
    title "symfony/ai-mate 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-11-29 47 → 2026-12-28 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ea21c72caf54` · [字段定义](../../DATASET.md)*
