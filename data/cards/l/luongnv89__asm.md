# luongnv89/asm

⭐ 980 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/luongnv89/asm) · [官网](https://luongnv.com/asm) · 个人维护

**为 AI 编程 agent 安装与管理技能的 CLI 工具**

agent-skill-manager（asm）是一个面向 AI agent 与自动化的可脚本化 CLI，支持跨 Claude Code、Codex、Cursor 等 21 个 provider 安装、搜索、审计与组织技能（共 7,298 个技能条目）。每条命令提供 --json 与 --yes 以支持非交互使用，提供安装前安全扫描、token 上下文占用统计、常驻审计与降级机制，以及不安装即可读取技能内容的 asm get。需 Node.js 22+ 与 git 2.20+，通过 npm 或 curl 脚本安装。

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

- 跨 21 个 provider 的统一技能清单与安装
- 安装前安全扫描（shell 执行、网络访问、凭据暴露）
- 常驻 token 成本统计与 residency 审计降级阶梯
- asm get 不安装即可输出技能内容，支持 --path 借用目录

## 适用场景

- 统一管理多个 AI 编程工具中分散安装的技能
- 在 CI 或 agent 脚本中用 JSON 输出自动化安装与审计
- 控制技能对 agent 上下文的常驻 token 占用
- 按需读取技能内容而不产生常驻开销

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: # CLI to install and manage agent skills
> L12: **agent-skill-manager** (`asm`) is a scriptable CLI built for AI agents and automation — install, search, audit, an
> L33: |**Providers**|21 providers (Agents, Claude Code, Pi, OpenCode, Codex, …)|

## 星数曲线

```mermaid
xychart-beta
    title "luongnv89/asm 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-12", "2026-12-14", "2026-12-18"]
    y-axis "stars" 973 --> 981
    line [974, 975, 976, 977, 976, 977, 978, 979, 980]
```

2026-11-19 974 → 2026-12-18 980（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `68314925a2f5` · [字段定义](../../DATASET.md)*
