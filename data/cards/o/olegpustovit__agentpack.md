# olegpustovit/agentpack

⭐ 18 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/olegpustovit/agentpack) · [官网](https://olegpustovit.github.io/agentpack) · 个人维护

**为编码 agent 固定技能与插件版本的项目清单与锁文件工具**

以 agentpack.toml 清单与 pack.lock 锁文件为核心，为编码 agent 固定 skills、plugins 与 MCP 服务器的版本，团队成员可从锁文件获得一致的包环境，通过 GitHub 添加技能并经 ap sync 同步。macOS 应用提供 Gateway 控制面，用于查看会话、管理包库并跨机器运行 agent 会话。提供 macOS/Linux/Windows 安装脚本、Homebrew cask 与 DMG 安装包，README 声明为 pre-release 软件，CLI 行为与锁文件布局可能在版本间变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 项目级 manifest + lockfile 固定 agent 包版本并提交共享
- 一键启动多个编码 agent（Claude Code/Cursor/Codex 等）
- Gateway 控制面跨机器查看与控制 agent 会话
- 从 GitHub 添加技能并经 ap sync 分发

## 适用场景

- 让团队所有成员的编码 agent 使用同一套技能与插件版本
- 在一台 macOS 应用里集中查看多机器上的 agent 会话
- 为项目引入可复现的 MCP 服务器与技能配置

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Pin skills, plugins, and MCP servers for your coding agents. Agentpack stages the same packages for your team from `
> L59: Agentpack's gateway lets you view and control sessions and manage your package library. Open the macOS app and clic

## 星数曲线

```mermaid
xychart-beta
    title "olegpustovit/agentpack 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-25"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-26 17 → 2026-12-25 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fc6e38d9699d` · [字段定义](../../DATASET.md)*
