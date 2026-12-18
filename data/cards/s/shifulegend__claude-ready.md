# shifulegend/claude-ready

⭐ 182 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/shifulegend/claude-ready) · 个人维护

**一键审计仓库并生成 Claude Code 配置的技能**

一个 Claude Code 手动技能 /claude-ready：对任意仓库做只读首扫，检查 git 状态、项目清单文件与既有 Claude 配置，输出差距报告后通过 3-5 个问答确认需求，随后生成精简的 CLAUDE.md（80 行以内目标）、按路径加载的 .claude/rules/ 规则、allow/ask/deny 权限与 hooks，以合并而非覆盖方式写入。安装支持全局、按仓库、symlink 三种范围，附带 validate.sh 校验脚本与 evals 行为测试场景。需要 Claude Code CLI v2.1+、Git 与 Bash。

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

- 只读审计仓库清单与既有配置后生成 CLAUDE.md、scoped 规则与权限/hooks
- 生成文件以合并方式写入，不覆盖已有 CLAUDE.md 与 settings.json
- 支持 --global/--repo/--symlink/--dry-run 四种安装方式
- 内置 evals.json 行为与安全测试场景及 validate.sh 校验脚本

## 适用场景

- 新项目首次接入 Claude Code 时快速生成配置
- 团队仓库统一提交 .claude/ 配置供协作共享
- 审计现有 CLAUDE.md 过长、规则冗余等配置问题

## 场景标签

 · 领域:AI 编程工具/配置工程

## 证据(README 行号)

> L3: One manual Claude Code skill (`/claude-ready`) that audits a repository and sets up a lean `CLAUDE.md`, path-scoped 
> L5: This repo covers only the initial repo setup and config audits you otherwise repeat on every project, without duplic

## 星数曲线

```mermaid
xychart-beta
    title "shifulegend/claude-ready 星数(近 15 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 77 --> 191
    line [86, 115, 137, 149, 161, 165, 170, 172, 175, 176, 177, 178, 179, 180, 182]
```

2026-11-30 86 → 2026-12-18 182（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `f868535e796d` · [字段定义](../../DATASET.md)*
