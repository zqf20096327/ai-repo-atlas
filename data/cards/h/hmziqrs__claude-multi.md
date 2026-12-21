# hmziqrs/claude-multi

⭐ 32 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/hmziqrs/claude-multi) · [官网](https://claude-multi.hmziq.xyz) · 个人维护

**为开发者运行多个隔离 Claude Code 实例，各配独立供应商与配置**

一个 CLI/TUI 工具，可在同一台机器上创建并管理多个互相隔离的 Claude Code 实例：每个实例拥有独立配置目录（~/.claude-<name>/）、插件、MCP 服务器与 claude-<name> 别名命令。通过内置的 20 个供应商模板写入 ANTHROPIC_BASE_URL 等环境变量，把 GLM、DeepSeek、Kimi、Qwen、MiniMax 等端点接到未修改的 claude 二进制上；插件与技能可通过符号链接同步回主配置。要求 Node.js 22+ 或 Bun 1+ 且本机已装 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键生成 claude-<name> 隔离实例命令与独立配置目录
- 内置 GLM/DeepSeek/Kimi/Qwen/MiniMax/StepFun 等 20 个供应商端点模板
- doctor 子命令备份并同步模板更新；插件/技能符号链接自动共享
- 不做 fork 或补丁，直接运行原版 claude 二进制

## 适用场景

- 在同一天切换不同供应商模板而不用手改 settings.json
- 为不同项目维护相互隔离的 Claude Code 配置与插件
- 避免为每家模型厂商单独学习其 CLI 工具

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Run multiple isolated Claude Code instances side by side. Each one gets its own provider, config directory, plugins
> L59: ## Providers
> L87: Each instance is a config dir at `~/.claude-<name>/` plus a wrapper script at `~/.local/bin/claude-<name>` that set

## 星数曲线

```mermaid
xychart-beta
    title "hmziqrs/claude-multi 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-22 32 → 2026-12-21 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5f92a16fa908` · [字段定义](../../DATASET.md)*
