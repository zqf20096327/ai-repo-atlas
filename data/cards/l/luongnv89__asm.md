# luongnv89/asm

⭐ 976 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/luongnv89/asm) · [官网](https://luongnv.com/asm) · 个人维护

**为 AI coding agent 统一安装、检索与审计 skills 的 CLI**

agent-skill-manager（asm）是一个面向 AI agent 与自动化的可脚本化 CLI：跨 Claude Code、Codex、Cursor 等 21 个 provider 安装、搜索、审计与组织 skills，目录收录 7,298 个 skills（88 个仓库）。所有命令支持 --json 与 --yes 实现非交互使用，另提供可选 TUI 本地浏览。关键机制包括安装前安全扫描（shell 执行/网络访问/凭证暴露）、常驻上下文 token 成本统计（stats --tokens）、residency 审计降级阶梯（installed/library/disabled/reference）以及 asm get 以零常驻方式读取 skill 正文。需要 Node.js 22+ 与 git 2.20+，MIT 许可、无遥测。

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

- 跨 21 个 provider 的统一 skills 清单与重复审计（asm list/audit）
- 每个 skill 的常驻 vs 正文 token 成本分别统计与 residency 审计
- 安装前安全扫描：shell 执行、网络访问、凭证暴露检测
- asm get 按 installed/library/index/registry 四级阶梯解析并输出 SKILL.md 正文

## 适用场景

- 统一管理散落在 Claude Code、Codex、Cursor 等多个 agent 的 skills 安装
- 控制 skills 对 agent 上下文窗口的常驻 token 开销
- 在 CI 或脚本中以 --json/--yes 非交互方式安装与审计 skills
- 安装前扫描第三方 skill 的安全风险

## 场景标签

 · 领域:开发工具/agent 生态

## 证据(README 行号)

> L10: # CLI to install and manage agent skills
> L12: **agent-skill-manager** (`asm`) is a scriptable CLI built for AI agents and automation — install, search, audit, an
> L33: |**Providers**|21 providers (Agents, Claude Code, Pi, OpenCode, Codex, …)|

## 星数曲线

```mermaid
xychart-beta
    title "luongnv89/asm 星数(近 15 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-04"]
    y-axis "stars" 958 --> 978
    line [962, 959, 966, 971, 972, 974, 975, 974, 973, 974, 975, 976, 977, 976, 976]
```

2026-11-01 962 → 2026-12-04 976（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `b2707065d3c1` · [字段定义](../../DATASET.md)*
