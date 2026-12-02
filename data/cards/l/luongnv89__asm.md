# luongnv89/asm

⭐ 976 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/luongnv89/asm) · [官网](https://luongnv.com/asm) · 个人维护

**为 AI 编码 agent 统一安装与管理技能的 CLI**

agent-skill-manager（asm）是一个面向 AI agent 与自动化的可脚本化 CLI，用于在 Claude Code、Codex、Cursor 等 21 个工具间安装、搜索、审计与组织技能。每个命令支持 --json 与 --yes 实现非交互使用；提供预安装安全扫描、重复与语义重叠审计、常驻上下文 token 成本统计，以及不安装即读取技能正文的 get 命令。另含可选 TUI；目录收录 88 个仓库的 7,298 个技能。要求 Node.js 22+ 与 git 2.20+。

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

- 跨 21 个 provider 的技能统一清单（asm list --json）
- 预安装安全扫描：shell 执行、网络访问、凭据暴露检查
- 常驻上下文 token 成本统计与 residency 审计降级阶梯
- asm get 不安装即输出技能正文，零常驻成本

## 适用场景

- 统一管理散落在多个 agent 工具目录中的技能
- 在 CI 或脚本中非交互地安装与审计技能
- 按 token 成本决定哪些技能降出常驻上下文
- 临时借取一个技能目录供单次任务使用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: **agent-skill-manager** (`asm`) is a scriptable CLI built for AI agents and automation — install, search, audit, an
> L10: # CLI to install and manage agent skills

## 星数曲线

```mermaid
xychart-beta
    title "luongnv89/asm 星数(近 17 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-02"]
    y-axis "stars" 958 --> 978
    line [959, 961, 962, 959, 966, 971, 972, 974, 975, 974, 973, 974, 975, 976, 977, 976, 976]
```

2026-10-30 959 → 2026-12-02 976（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `c73b38a73b73` · [字段定义](../../DATASET.md)*
