# Lommix/blitzdenk

⭐ 15 · Zig · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Lommix/blitzdenk) · [官网](https://blitzdenk.com) · 个人维护

**用 Lua 配置和扩展的极简编程 Agent 运行框架**

面向 POSIX 的极简 coding harness，以单个小于 2MB 的二进制发布，内置 vendored Lua、无外部依赖。核心机制包括持久化多 agent 会话与恢复、MCP 与 Skill 支持（含 OAuth 远程 MCP）、热重载、基于 Git 仓库与 LSP 的类 Neovim 插件 API，以及从 Lua 渲染自定义 widget 的 TUI。配置通过 blitz.lua 完成，需至少设置一个 provider 的密钥环境变量。版本更新通过 blitz update 拉取 GitHub release 二进制。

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

- 单二进制分发（<2MB、内存占用低于 99MB），无外部依赖
- 持久化多 agent 会话，blitz continue 恢复、blitz sessions 列出
- 类 Neovim 的 Lua 插件 API，插件即 Git 仓库并受 LSP 支持
- MCP 与 Skill 支持，含 OAuth 远程 MCP

## 适用场景

- 在终端 TUI 中运行多 agent 编程会话并可随时恢复
- 用 Lua 插件自定义 agent 工具与界面 widget
- 通过 MCP/Skill 接入远程工具与领域技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A minimal coding harness for POSIX. No dependencies, vendored Lua.
> L19: - MCP and Skill support (including remote mcp with oauth)
> L20: - Multi-provider: any OpenAI or Anthropic chat/response schema supported, including local AI.

## 星数曲线

```mermaid
xychart-beta
    title "Lommix/blitzdenk 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-25", "2026-12-31"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-02 13 → 2026-12-31 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1095a59003f1` · [字段定义](../../DATASET.md)*
