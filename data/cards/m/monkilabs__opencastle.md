# monkilabs/opencastle

⭐ 84 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/monkilabs/opencastle) · [官网](http://www.opencastle.dev/) · 组织维护

**团队级 AI 编码助手配置与记忆共享的编译管理工具**

OpenCastle 把 AI 编码助手的指令、技能、Agent 定义与项目事实存入仓库，编译为各助手（Claude Code、VS Code/Copilot、Cursor、Windsurf、OpenCode、Codex、Antigravity）的原生格式。Agent 停止时经钩子把项目相关记忆转为 lesson，随 PR 评审、全员加载；组织基线为 npm 包形式可跨仓库继承，并带 MCP 服务器策略收紧与 lock 文件漂移检查。自身不运行 agent，不需服务器与账号，依赖 Node.js 22.5+、git 与至少一个助手。含实验性 Convoy 多任务并行引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将仓库内的指令/技能/Agent 编译为 7 种助手的原生配置格式
- Agent 停止钩子把项目记忆转为 lesson，随 PR 评审并全员自动加载
- 组织基线作为 npm 包/Agent Plugin 跨仓库扩展，策略只可收紧
- sync --check 与 lock.json 支持在 CI 中检测配置漂移

## 适用场景

- 新成员克隆仓库后助手即继承团队既有经验
- 统一管理多仓库的组织级助手标准与 MCP 策略
- 在 CI 中校验助手配置未漂移

## 场景标签

`提示工程` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L37: **With the tools you have, or on its own.** OpenCastle runs no agent, no
> L118: |**Claude Code**|`CLAUDE.md`, `.claude/agents/`, commands in `.claude/commands/oc/`|`.claude/skills/`|`.mcp.json`|

## 星数曲线

```mermaid
xychart-beta
    title "monkilabs/opencastle 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 80 --> 85
    line [81, 82, 83, 84, 83, 84, 84]
```

2026-11-23 81 → 2026-12-22 84（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `75da422a8a5b` · [字段定义](../../DATASET.md)*
