# symfony/ai-mate

⭐ 47 · PHP · MIT · 推送 2026-12-21 · [GitHub](https://github.com/symfony/ai-mate) · [官网](https://symfony.com/packages/ai-mate) · 组织维护

**为 Symfony 项目向编码 Agent 暴露项目感知开发工具的 CLI**

Symfony AI 的 Mate 组件，以 `vendor/bin/mate` 命令行形式提供，将项目感知的开发工具暴露给编码 Agent（Claude Code、Codex、Cursor 等）与开发者。Agent 按需通过 `--help`/`tools:inspect` 读取工具 schema，而非预先加载；支持工具/资源的列表、检查与调用，输出可加 `--format=json`；支持 `#[MateTool]` 等扩展点与社区扩展发现，需 Symfony Flex 或手动配置。仅用于开发环境，向后兼容承诺较窄，不覆盖工具响应内容与 agent 指令。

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

- 向 Claude Code、Codex、Cursor 等编码 Agent 暴露 Symfony 项目开发工具
- tools/resources 的列表、检查与调用命令，支持 JSON 机器可读输出
- 提供 #[MateTool]/#[MateResource] 扩展点与 mate/config.php 自定义
- Symfony Flex recipe 在 composer install/update 后刷新扩展发现

## 适用场景

- 让编码 Agent 直接调用 Symfony profiler 等项目内工具
- 在 Symfony 项目中定制和扩展供 Agent 使用的工具与资源
- 以 JSON 输出在脚本或流水线中调用项目调试命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: The Mate component provides a command-line assistant (`vendor/bin/mate`) that exposes
> L4: project-aware development tools to coding agents (Claude Code, Codex, Cursor, …) and

## 星数曲线

```mermaid
xychart-beta
    title "symfony/ai-mate 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-22"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-11-23 46 → 2026-12-22 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3e4273b5253d` · [字段定义](../../DATASET.md)*
