# mensfeld/craftdesk

⭐ 67 · TypeScript · 推送 2026-12-02 · [GitHub](https://github.com/mensfeld/craftdesk) · [官网](http://craftdesk.ai/) · 个人维护

**面向开发者的 Claude Code skills/agents 包管理器 CLI**

CraftDesk CLI 是一个针对 AI 能力资源的包管理工具，用 npm 安装，管理 Claude Code 的 skills、agents、commands、hooks、plugins 与 collections，支持从 git 仓库或 registry 安装、锁定版本、递归依赖解析、monorepo 子目录抽取，并将配置写入 `.claude/settings.json`。还可将 crafts 转换为 Cursor、Continue.dev 等编辑器格式，并通过基于复制与 SHA-256 校验的机制在多个 AI 助手目录间同步；支持将本地项目专属技能以 embedded 方式提交进仓库。运行需 Node.js >= 20、Git 与 npm/yarn。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 git 仓库或 registry 安装 skills/agents/commands/hooks/plugins，支持版本锁定与递归依赖解析
- 多助手同步：以 `.claude/skills/` 为规范源，复制到 Cursor/Windsurf/Continue.dev 等目录并用 SHA-256 检测漂移
- 格式转换：SKILL.md 可转换为 Cursor `.mdc`、`.cursorrules`、Continue.dev prompts/rules 等格式
- embedded 本地技能：与受管依赖区分，自动生成 `.claude/skills/.gitignore`

## 适用场景

- 在团队中统一安装、锁定并共享 Claude Code 技能与 agent 依赖
- 同一套技能在 Claude Code、Cursor、Windsurf 等编辑器间保持同步
- 把项目专属 AI 技能作为代码的一部分提交进仓库管理
- 在 CI 中批量将技能转换成多种 AI 编辑器格式

## 场景标签

 · 领域:开发者工具/AI 能力依赖管理

## 证据(README 行号)

> L5: The command-line interface for managing your Coding AI capabilities. Similar to npm for JavaScript or bundler for Ru
> L13: CraftDesk is a package manager for AI capabilities used in Claude Code and other AI development environments. It al
> L253: **Supported AI Assistants:**

## 星数曲线

```mermaid
xychart-beta
    title "mensfeld/craftdesk 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-04", "2026-12-07"]
    y-axis "stars" 65 --> 68
    line [67, 66, 67, 67]
```

2026-11-07 67 → 2026-12-07 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `bc6c5f20bcee` · [字段定义](../../DATASET.md)*
