# petekp/claude-code-setup

⭐ 50 · Shell · MIT · 推送 2026-11-30 · [GitHub](https://github.com/petekp/claude-code-setup) · 个人维护

**个人 Claude Code / Codex 配置模板：技能链接与设置同步**

作者公开的 Claude Code 与 OpenAI Codex 个人配置仓库，供 fork 后自用：skills/ 内的 Markdown 技能通过 setup.sh 以符号链接接入 Claude Code、Codex、Gemini CLI 与 Antigravity 的技能目录；mods/ 内是带 TypeScript hooks 的 Claude Code 插件（如收集会话待办事项的 inbox mod）；另附 link-skills、skill-doctor、validate、设置快照/差异、技能用量统计、状态栏等 shell 脚本。纯 shell/Markdown/TypeScript，无构建步骤，需 PyYAML 运行 validate.sh。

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

- setup.sh 一键把 skills 链接进 Claude Code、Codex、Gemini CLI 技能目录
- settings-snapshot.sh 将 Claude Code settings.json 快照到私有仓库并在新机器恢复
- skill-usage.sh 从会话日志统计各技能使用频次
- mods/ 提供运行在 Claude Code 内的 TypeScript hooks 插件（含 inbox mod）

## 适用场景

- fork 后维护自己在多个 AI 编码 CLI 间共享的技能库
- 换机器时同步恢复 Claude Code 设置
- 审计技能链接健康度与使用统计

## 场景标签

 · 领域:开发者工具/AI 编码工作流

## 证据(README 行号)

> L3: My configuration for Claude Code and OpenAI Codex: skills, hook scripts, Claude
> L15: `setup.sh` creates these links:
> L44: `mods/` holds Claude Code mods: plugins whose TypeScript hooks run inside

## 星数曲线

```mermaid
xychart-beta
    title "petekp/claude-code-setup 星数(近 4 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-29", "2026-12-04"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-11-01 48 → 2026-12-04 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `d7beef4a6f58` · [字段定义](../../DATASET.md)*
