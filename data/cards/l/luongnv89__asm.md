# luongnv89/asm

⭐ 977 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/luongnv89/asm) · [官网](https://luongnv.com/asm) · 个人维护

**面向 AI 编码 agent 的技能安装与管理 CLI**

agent-skill-manager（asm）是一个可脚本化 CLI，用于跨 Claude Code、Codex、Cursor 等 21 个提供方安装、搜索、审计与组织 agent 技能，目录收录 7,298 个技能。每条命令支持 --json 与 --yes 供脚本与 CI 非交互使用；安装前校验 frontmatter 并扫描安全风险；统计各技能占用的常驻上下文 token，提供 residency 审计与降级路径（library/disable/get）；另有可选 TUI。MIT 许可，无账号与遥测，需 Node.js 22+ 与 git 2.20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 21 个提供方的统一技能清单、安装与去重审计
- 安装前 frontmatter 校验与安全扫描（shell 执行/网络访问/凭据暴露）
- 常驻上下文 token 统计与 residency 审计及降级阶梯
- asm get 零常驻成本读取 SKILL.md，输出可管道

## 适用场景

- 统一查看与管理分散在多个 AI 编码工具中的技能
- 在 CI 或 agent 脚本中以 JSON 输出自动化安装与审计
- 控制技能对 agent 上下文窗口的 token 占用
- 安装前扫描技能的安全风险

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: # CLI to install and manage agent skills
> L12: **agent-skill-manager** (`asm`) is a scriptable CLI built for AI agents and automation — install, search, audit, an
> L34: |**Agent-ready CLI**|`--json`, `--yes`, `--machine` on list, search, install, audit, eval|

## 星数曲线

```mermaid
xychart-beta
    title "luongnv89/asm 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-07"]
    y-axis "stars" 958 --> 978
    line [959, 966, 971, 972, 974, 975, 974, 973, 974, 975, 976, 977, 976, 977, 977]
```

2026-11-07 959 → 2026-12-07 977（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `2f8d844934d0` · [字段定义](../../DATASET.md)*
