# petekp/claude-code-setup

⭐ 50 · Shell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/petekp/claude-code-setup) · 个人维护

**可 fork 的 Claude Code/Codex 配置集：技能、钩子与同步脚本**

作者的 Claude Code 与 OpenAI Codex 个人配置仓库：包含多个 SKILL.md 格式的技能、TypeScript 钩子插件（mods）、以及把技能链接到 Claude Code、Codex、Gemini CLI 的 setup.sh 安装脚本。提供 skill-doctor 链接体检、settings 快照同步到私有仓库、技能使用统计等 Shell 脚本。无构建步骤，git clone 后运行 setup.sh 即完成部署；文档给出 fork 后定制为个人配置的步骤。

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

- setup.sh 将技能链接到 ~/.claude、~/.codex、~/.gemini 多个目录
- settings-snapshot.sh 将 Claude Code 设置快照同步/对比
- skill-usage.sh 从会话日志统计技能使用频次
- --undo 一键移除链接，skill-doctor 检查链接健康

## 适用场景

- 在多台机器间同步 Claude Code 技能与配置
- 为 Claude Code/Codex/Gemini CLI 统一安装管理 agent 技能
- fork 后定制一套自己的 agent 开发环境配置

## 场景标签

 · 领域:AI 开发工具/配置管理

## 证据(README 行号)

> L3: My configuration for Claude Code and OpenAI Codex: skills, hook scripts, Claude
> L12: ./setup.sh

## 星数曲线

```mermaid
xychart-beta
    title "petekp/claude-code-setup 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-25"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-11-26 49 → 2026-12-25 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `652e1dd3cc75` · [字段定义](../../DATASET.md)*
