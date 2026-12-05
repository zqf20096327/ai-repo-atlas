# luongnv89/asm

⭐ 976 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/luongnv89/asm) · [官网](https://luongnv.com/asm) · 个人维护

**为 AI 编码 agent 安装与管理技能的 CLI**

agent-skill-manager（asm）是一个面向 AI agent 与自动化场景的脚本化 CLI，用于在 Claude Code、Codex、Cursor 等 21 个工具间安装、搜索、审计和整理技能（skills）。每个命令支持 --json 与 --yes 实现非交互使用，可选 TUI 用于本地浏览。提供安装前去重、安全扫描（shell 执行/网络访问/凭据暴露）、常驻上下文 token 成本统计与 residency 审计、语义重叠检测、技能创作与发布管线，以及无需安装直接读取技能内容的 asm get。需 Node.js 22+ 与 git 2.20+。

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

- 跨 21 个 provider 的统一技能清单与 JSON 输出（--json/--yes/--machine）
- 安装前安全扫描：检测 shell 执行、网络访问与凭据暴露
- 常驻上下文成本统计与 residency 审计（asm stats --tokens / audit residency）
- asm get 不安装直接输出技能内容，支持四级解析阶梯并报告来源

## 适用场景

- 统一查看多个 AI 编码工具中已安装、重复或过期的技能
- 让 agent 通过 JSON 输出自主决定安装、删除或审计哪些技能
- 控制技能对上下文窗口的 token 占用并降级低价值技能
- 在安装前扫描第三方技能的安全风险

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10: # CLI to install and manage agent skills
> L12: **agent-skill-manager** (`asm`) is a scriptable CLI built for AI agents and automation — install, search, audit, an
> L34: |**Agent-ready CLI**|`--json`, `--yes`, `--machine` on list, search, install, audit, eval|

## 星数曲线

```mermaid
xychart-beta
    title "luongnv89/asm 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-05"]
    y-axis "stars" 958 --> 978
    line [962, 959, 966, 971, 972, 974, 975, 974, 973, 974, 975, 976, 977, 976, 976]
```

2026-11-02 962 → 2026-12-05 976（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `ad6775774880` · [字段定义](../../DATASET.md)*
