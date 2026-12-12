# luongnv89/asm

⭐ 978 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/luongnv89/asm) · [官网](https://luongnv.com/asm) · 个人维护

**为 AI 编码 agent 安装与审计 skills 的 CLI 管理器**

agent-skill-manager（asm）是一个面向 AI agent 与自动化的可脚本化 CLI，用于跨 Claude Code、Codex、Cursor 等 21 个 provider 安装、搜索、审计与组织 skills。每个命令支持 --json 与 --yes 以便非交互使用，另提供可选 TUI。机制包括安装前 frontmatter 校验与安全扫描（shell 执行/网络访问/凭据暴露）、registry commit 锁定、常驻上下文 token 统计、重复与语义重叠审计、--library 本地库与跨工具链接。需 Node.js 22+ 与 git 2.20+；MIT 许可，无账号与遥测。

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

- 跨 21 个 provider 的 skills 统一清单（asm list --json）
- 安装前安全扫描：检测 shell 执行、网络访问、凭据暴露
- 常驻 token 成本统计与 residency 审计（stats --tokens / audit residency）
- asm get 免安装读取 SKILL.md 正文，零常驻成本

## 适用场景

- 统一查看分散在多个 agent 工具目录下的已安装 skills
- 安装前扫描第三方 skill 的安全风险
- 统计并削减 skills 占用的 agent 上下文成本
- 在 CI 或脚本中用 JSON 输出驱动 skill 的安装与清理

## 场景标签

 · 领域:开发者工具/AI agent 生态

## 证据(README 行号)

> L12: **agent-skill-manager** (`asm`) is a scriptable CLI built for AI agents and automation — install, search, audit, an
> L33: |**Providers**|21 providers (Agents, Claude Code, Pi, OpenCode, Codex, …)|
> L47: 1. Install `asm` once (npm or curl).

## 星数曲线

```mermaid
xychart-beta
    title "luongnv89/asm 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-12"]
    y-axis "stars" 972 --> 979
    line [974, 975, 974, 973, 974, 975, 976, 977, 976, 977, 978]
```

2026-11-13 974 → 2026-12-12 978（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `6f87783baaeb` · [字段定义](../../DATASET.md)*
