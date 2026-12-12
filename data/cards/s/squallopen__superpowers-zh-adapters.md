# squallopen/superpowers-zh-adapters

⭐ 40 · PowerShell · MIT · 推送 2026-11-04 · [GitHub](https://github.com/squallopen/superpowers-zh-adapters) · 组织维护 · 中文 README

**为 8 款 AI 编程工具提供 superpowers 技能的中文适配安装层**

该仓库将上游 obra/superpowers 的 15 个 skill 接入 Cline、Claude Code、Codex、Droid、OpenCode、CodeBuddy、ZCode、Qoder CN 八款工具，不重写 skill 本体，而是补齐中文触发词、中文文档输出（默认中文文件名如需求分析.md）与安装更新流程。提供 PowerShell 安装/更新/刷新上游脚本，支持 User/Project 两种作用域；安装前自动备份到 ~/.superpowers-backups，只更新专用说明段不整文件覆盖；对 Codex 等工具的高风险场景（worktree、branch/push/PR）做硬限制。官方脚本链路仅维护 Windows + PowerShell 7 + Git for Windows。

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

- 保留上游 15 个 skill，叠加中文触发词与中文文档输出
- 安装前自动备份，CLAUDE.md/AGENTS.md/CODEBUDDY.md 只更新专用说明段
- 提供 PowerShell 一键安装、更新与刷新上游脚本（User/Project 作用域）
- 支持通过 data/zh-cn-skill-triggers.json 自定义中文触发词

## 适用场景

- 在 Cline/Claude Code 等工具中用中文说法触发 superpowers skill
- 让 skill 产出的计划、评审、设计文档默认为简体中文
- 安全地安装更新 skill 且不破坏已有配置文件

## 场景标签

 · 领域:开发者工具/AI 编程助手生态

## 证据(README 行号)

> L3: 把 `obra/superpowers` 接到 `Cline`、`Claude Code`、`Codex`、`Droid`、`OpenCode`、`CodeBuddy`、`ZCode`、`Qoder CN`，补上中文触发、中文文档输
> L25: - 15 个上游 skill 仍然保留，核心做法还是以上游英文 `SKILL.md` 为准
> L116: - 当前仓库的官方脚本链路仍然只维护 `Windows + PowerShell 7 + Git for Windows`

## 星数曲线

```mermaid
xychart-beta
    title "squallopen/superpowers-zh-adapters 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-22", "2026-12-05", "2026-12-09", "2026-12-12"]
    y-axis "stars" 38 --> 41
    line [39, 40, 39, 40, 40]
```

2026-11-13 39 → 2026-12-12 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `296bb10305ea` · [字段定义](../../DATASET.md)*
