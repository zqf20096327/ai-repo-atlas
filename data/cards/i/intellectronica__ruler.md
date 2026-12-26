# intellectronica/ruler

⭐ 3,030 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/intellectronica/ruler) · 个人维护

**给团队统一分发 AI 编码助手指令的 CLI 工具**

Ruler 将 AI 编码助手的指令集中存放在 .ruler/ 目录（Markdown 规则文件与 ruler.toml 配置），由 CLI 自动生成/更新到 GitHub Copilot、Claude Code、Cursor、Aider、Codex 等 30 余个 agent 的配置文件，并同步 MCP 服务器设置、skills 与 subagents 传播，自动维护 .gitignore。支持嵌套 .ruler/ 目录以适配 monorepo，提供 revert 回滚与 .bak 备份。需 Node.js ^20.19.0 以上，README 标注为 Beta Research Preview，嵌套模式为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一规则源自动分发到 30+ 个受支持 AI agent 的配置文件
- MCP 服务器设置统一管理与传播
- 嵌套 .ruler/ 目录支持复杂项目结构
- revert 命令从备份恢复或删除生成文件

## 适用场景

- 团队多 AI 编码工具共用同一套指令
- monorepo 各子项目使用上下文专属规则
- 切换规则配置后恢复原始配置文件

## 场景标签

 · 领域:开发者工具/AI 编码助手指令管理

## 证据(README 行号)

> L31: Ruler solves this by providing a **single source of truth** for all your AI agent instructions, automatically distr
> L37: - **Automatic Distribution**: Ruler applies these rules to configuration files of supported AI agents
> L43: ## Supported AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "intellectronica/ruler 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2999 --> 3030
    line [3001, 3002, 3004, 3006, 3007, 3008, 3014, 3015, 3017, 3018, 3019, 3020, 3023, 3024, 3025, 3026, 3027, 3028, 3028]
```

2026-11-27 3,001 → 2026-12-26 3,028（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e693e73d5961` · [字段定义](../../DATASET.md)*
