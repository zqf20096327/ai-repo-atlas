# nimadorostkar/Claude-Skills-collection

⭐ 44 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nimadorostkar/Claude-Skills-collection) · [官网](https://github.com/nimadorostkar/Claude-Skills-collection) · 个人维护

**面向 Claude Code 等 AI agent 的开发技能合集（139 个，17 类）**

以 Markdown 简报形式编写的 agent 技能合集，共 139 个技能、17 个类别（语言、开发、前后端、DevOps、数据、安全、测试等），按 7 个工作场景打包。技能由 agent 在任务匹配时自动加载，无需显式调用；可通过 Claude Code /plugin 命令按包安装，也可用 Node.js 22+ 的 skills CLI 或仓库自带的 Python 安装脚本安装到 Codex、Cursor、GitHub Copilot、Gemini CLI 等支持 skills 的 agent，或打包 ZIP 上传到 claude.ai/Claude Desktop。README 提示每条已装描述都会占用上下文，故不提供全量安装插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 139 个技能覆盖 17 个类别，按 7 个工作场景打包安装
- 支持 Claude Code 插件市场、npx skills CLI、Python 安装脚本三条安装路径
- 可安装到 Codex、Cursor、GitHub Copilot、Gemini CLI 等多种 agent
- 支持项目级安装（.claude/skills）以便团队共享提交

## 适用场景

- 为 Claude Code 配置前端、后端、DevOps 等场景的开发技能包
- 把同一套技能安装到 Codex 或 GitHub Copilot 等其他 agent
- 在团队仓库中提交共享的项目级技能
- 为 LLM 应用开发配置 RAG、prompt 工程、评测等 AI 工程技能

## 场景标签

`编码 Agent` `精选清单` · 领域:编码与开发

## 证据(README 行号)

> L7: A skill is a short Markdown briefing that your agent loads when the task calls for it. You never invoke one. You des
> L83: **139 skills in 17 categories.** Open one to see its skills and its install line.

## 星数曲线

```mermaid
xychart-beta
    title "nimadorostkar/Claude-Skills-collection 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-20"]
    y-axis "stars" 37 --> 45
    line [38, 39, 40, 41, 42, 43, 44, 44]
```

2026-11-21 38 → 2026-12-20 44（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c0d9ec58563d` · [字段定义](../../DATASET.md)*
