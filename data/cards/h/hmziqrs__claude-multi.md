# hmziqrs/claude-multi

⭐ 32 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hmziqrs/claude-multi) · [官网](https://claude-multi.hmziq.xyz) · 个人维护 · 中文 README

**为开发者并行运行多个隔离 Claude Code 实例的工具**

claude-multi 是一个 CLI 工具，用于并排运行相互隔离的 Claude Code 实例：每个实例拥有独立的 provider、配置目录（~/.claude-<name>/）、插件、MCP 服务器和 claude-<name> 命令。内置 21 个 provider 模板（GLM、MiniMax、DeepSeek、MiMo、Kimi、Qwen、OpenRouter 等），通过写入 ANTHROPIC_BASE_URL 等环境变量切换后端；插件与技能可自动同步回主配置。需 Node.js 22+ 或 Bun 1+，用户自备各 provider 的 API key，支持 macOS/Linux/Windows。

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

- 每个实例独立配置目录、插件、MCP 服务器与 claude-<name> 命令
- 内置 21 个 provider 模板，覆盖 GLM/Kimi/Qwen/DeepSeek/MiMo 等
- 插件与技能自动同步到所有实例，可按实例关闭
- 提供 doctor check/fix 子命令处理模板变更与备份

## 适用场景

- 同机并存多个 provider 配置的 Claude Code 实例，无需手改 settings.json
- 为不同项目分配独立插件与 MCP 服务器配置
- 切换服务商后保留 /loop、skills、插件等既有工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Run isolated Claude Code instances side by side. Each one has its own provider, config directory, plugins, MCP serv
> L78: Each instance is a config directory at `~/.claude-<name>/` and a wrapper script at `~/.local/bin/claude-<name>`. Th

## 星数曲线

```mermaid
xychart-beta
    title "hmziqrs/claude-multi 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-04 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d100de0b1c82` · [字段定义](../../DATASET.md)*
