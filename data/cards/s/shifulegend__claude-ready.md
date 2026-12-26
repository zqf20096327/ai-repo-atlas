# shifulegend/claude-ready

⭐ 273 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/shifulegend/claude-ready) · 个人维护

**给 Claude Code 用户一键审计仓库并生成 CLAUDE.md、规则与权限配置的技能**

一个手动触发的 Claude Code 技能 /claude-ready：对仓库做只读首轮审计（git 状态、项目清单文件、已有 Claude 配置），输出差距报告，经 3-5 个问答确认后写入精简的 CLAUDE.md、按路径加载的 .claude/rules/ 规则、settings.json 的 allow/ask/deny 权限与 hooks，并合并而非覆盖已有配置。提供全局/单仓库/软链接三种安装方式与 dry-run 预览，附 Node/Python 起始模板、校验脚本和行为测试场景。仅支持装有 Claude Code CLI 的环境。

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

- /claude-ready 技能审计仓库并生成 CLAUDE.md、路径作用域规则、权限与 hooks
- 三种安装范围：--global/--repo/--symlink，支持 --dry-run 预览
- 写入时合并已有配置而非覆盖，CLAUDE.md 目标 80 行以内
- 附 settings 陷阱说明与 /doctor prompt-audit 等内置校验流程

## 适用场景

- 新项目接入 Claude Code 时一次性生成精简的项目配置
- 团队共享统一的 CLAUDE.md 与权限规则并提交到仓库
- 用 deny 规则和 hooks 阻止读取 .env 等敏感路径
- 模型升级后用 prompt-audit 清理过时规则

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: One manual Claude Code skill (`/claude-ready`) that audits a repository and sets up a lean `CLAUDE.md`, path-scoped 
> L11: * Claude Code CLI (`v2.1.286+` recommended for `/doctor prompt-audit`, `/auto-mode-setup`, and pre-commit `/verify`
> L115: * skills/claude-ready/SKILL.md: Manual-only `/claude-ready` skill (`disable-model-invocation: true`, kept under 12

## 星数曲线

```mermaid
xychart-beta
    title "shifulegend/claude-ready 星数(近 18 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 68 --> 291
    line [86, 115, 137, 149, 161, 165, 170, 172, 175, 176, 177, 178, 179, 180, 182, 183, 182, 273]
```

2026-11-30 86 → 2026-12-26 273（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5e45755f723b` · [字段定义](../../DATASET.md)*
