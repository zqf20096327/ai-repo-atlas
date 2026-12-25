# monkilabs/opencastle

⭐ 84 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/monkilabs/opencastle) · [官网](http://www.opencastle.dev/) · 组织维护

**团队级 AI 编码助手记忆与配置的仓库化编译工具**

OpenCastle 把团队的指令、技能、Agent 定义与 Agent 记忆沉淀到仓库中，编译为 Claude Code、Copilot、Cursor、Windsurf、OpenCode、Codex、Antigravity 各自的原生配置格式。Agent 停止时由 hook 将项目相关记忆转为 lesson，随 PR 审查并在下次任务前加载。支持组织级 baseline（npm 包/Agent Plugin）跨仓库扩展、MCP 服务器策略收紧、lock 文件与 CI 一致性检查。自身不运行 agent，无需服务器或账号，需 Node.js 22.5+。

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

- 一套源配置编译为 7 种助手原生格式（instructions/skills/MCP config）
- hook 将 Agent 记忆转为 lesson，随 PR 审查并自动加载
- 组织级 baseline 以 npm 包/Agent Plugin 形式跨仓库扩展
- sync --check 写入 GitHub Actions 做配置漂移检查

## 适用场景

- 让新同事克隆仓库后其编码助手直接继承团队经验
- 在 PR 中审查 AI 助手学到的项目经验与配置变更
- 多仓库统一组织级助手标准与 MCP 策略

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L26: OpenCastle makes it the team's. Instructions, skills and agents live in the
> L37: **With the tools you have, or on its own.** OpenCastle runs no agent, no
> L117: |Assistant|Instructions|Skills|MCP config|

## 星数曲线

```mermaid
xychart-beta
    title "monkilabs/opencastle 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-25"]
    y-axis "stars" 80 --> 85
    line [81, 82, 83, 84, 83, 84, 84]
```

2026-11-26 81 → 2026-12-25 84（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d903e4e2bc64` · [字段定义](../../DATASET.md)*
