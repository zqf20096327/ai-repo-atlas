# kochetkov-ma/claude-brewcode

⭐ 43 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kochetkov-ma/claude-brewcode) · [官网](https://doc-claude.brewcode.app/) · 个人维护

**为 Claude Code 提供插件市场：评审、规划、语义搜索与文档发布**

面向 Claude Code 的插件套件，通过 marketplace 命令安装，包含三个 mods（快捷占位符触发评审指令、规划提效、定时提醒）与三个插件（brewcode/brewtools/brewdoc）。提供 13 个 skills 与 6 个 agents：仓库语义搜索（semble）、项目规范文档、项目 agents、深度评审命令 /superreview、文件任务板、文本压缩与去 AI 味、文档发布为网页、子代理时限等。要求 Claude Code 2.1.333+、macOS 13+（测试通过于 Linux，不支持原生 Windows）、Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `++` 占位符语法触发评审、规划、接管会话等预置工作流（如 ++r、++m、++take）
- 13 个 skills 与 6 个 agents，含代码语义搜索、深度评审 /superreview、文件任务板
- mods 可修改 Claude Code 本身行为（评审指令、规划 effort、定时提醒）
- brewpage 发布技能支持其他宿主与 BrewPage MCP server

## 适用场景

- 为项目一键安装代码搜索、规范、评审命令与任务板
- 合并前对分支做多 agent 深度评审并复现发现
- 压缩 prompt 与文档以减少 token 用量
- 将报告或文档一键发布为可分享网页

## 场景标签

`多智能体` `语义搜索` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L8: Add-ons for Claude Code, all from one marketplace:
> L11: - **Three plugins** prepare a repository for work with Claude: code search by meaning, written conventions, project
> L125: |Claude Code 2.1.333 or newer|required by the mods; use a current version for the plugins too|

## 星数曲线

```mermaid
xychart-beta
    title "kochetkov-ma/claude-brewcode 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-05", "2026-12-18", "2026-12-26"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-27 40 → 2026-12-26 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e342bb485eec` · [字段定义](../../DATASET.md)*
