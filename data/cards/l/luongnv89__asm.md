# luongnv89/asm

⭐ 977 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/luongnv89/asm) · [官网](https://luongnv.com/asm) · 个人维护

**为 AI 编码 agent 统一安装与管理技能的 CLI**

面向 AI agent 与自动化的可脚本化 CLI：跨 Claude Code、Codex、Cursor 等 21 个 provider 统一列出、搜索、安装、审计技能，目录收录 88 个仓库的 7,298 条技能。所有命令支持 --json 与 --yes 实现非交互使用；安装前做 frontmatter 校验与安全扫描（shell 执行、网络访问、凭据暴露）；提供常驻上下文 token 统计与 residency 审计，以及不安装、仅输出 SKILL.md 正文的 asm get 参考层。需 Node.js 22+ 与 git 2.20+，MIT 许可，无账号与遥测。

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

- 跨 21 个 provider 的统一技能清单与管理（list/search/install/audit）
- 全部命令支持 --json/--yes，供 agent 与 CI 非交互调用
- 安装前安全扫描（shell exec、网络访问、凭据暴露）与注册表 commit 锁定
- 常驻 token 统计、residency 审计与零常驻的 asm get 参考层

## 适用场景

- 多个 AI 编码工具各装了一份技能时统一盘点与去重
- 让 agent 脚本化地搜索、安装、审计技能并解析 JSON 输出
- 控制技能描述占用的上下文 token 预算
- 安装前扫描技能是否含危险命令或凭据暴露

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: # CLI to install and manage agent skills
> L12: **agent-skill-manager** (`asm`) is a scriptable CLI built for AI agents and automation — install, search, audit, an

## 星数曲线

```mermaid
xychart-beta
    title "luongnv89/asm 星数(近 13 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-09"]
    y-axis "stars" 970 --> 978
    line [971, 972, 974, 975, 974, 973, 974, 975, 976, 977, 976, 977, 977]
```

2026-11-10 971 → 2026-12-09 977（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `50b80066dc07` · [字段定义](../../DATASET.md)*
