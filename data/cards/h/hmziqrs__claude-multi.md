# hmziqrs/claude-multi

⭐ 32 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/hmziqrs/claude-multi) · [官网](https://claude-multi.hmziq.xyz) · 个人维护 · 中文 README

**为 Claude Code 运行多套隔离实例，各接不同模型提供商**

一个 Node/Bun 全局 CLI 与终端 UI 工具，用于并行运行多个相互隔离的 Claude Code 实例：每个实例拥有独立的配置目录（~/.claude-<name>/）、提供商模板、API key、插件、MCP 服务器与 claude-<name> 别名命令。内置 GLM、MiniMax、DeepSeek、小米 MiMo、Kimi、Qwen 等提供商端点模板，通过写入 ANTHROPIC_BASE_URL 等环境变量实现接入；底层运行未经修改的 claude 二进制（需 Node 22+/Bun 1+ 且已安装 Claude Code），提供 doctor 检查修复与插件/技能符号链接同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向导式创建隔离实例，生成 claude-<name> 独立命令与独立配置目录
- 内置 GLM/MiniMax/DeepSeek/MiMo/Kimi/Qwen 提供商端点模板
- 不 fork 不 patch，通过 CLAUDE_CONFIG_DIR 包装运行原版 claude 二进制
- doctor check/fix 管理模板更新，插件与技能可跨实例同步符号链接

## 适用场景

- 在多个模型提供商之间切换而无需手改 settings.json
- 为不同项目维护互相隔离的 Claude Code 配置与插件集
- 同一台机器并行使用多家编码模型套餐

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L5:  Run multiple isolated Claude Code instances side by side. Each one gets its own provider, config directory, plugins
> L50: That's the only command to remember. Everything else happens in the terminal UI: pick Add new instance, and the wiz
> L79: Each instance is a config dir at `~/.claude-<name>/` plus a wrapper script at `~/.local/bin/claude-<name>` that set

## 星数曲线

```mermaid
xychart-beta
    title "hmziqrs/claude-multi 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-12-08"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-08 31 → 2026-12-08 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d31ea8ac5f07` · [字段定义](../../DATASET.md)*
