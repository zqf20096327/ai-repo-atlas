# luongnv89/asm

⭐ 980 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/luongnv89/asm) · [官网](https://luongnv.com/asm) · 个人维护

**给 AI 编码 agent 管理技能的 CLI：跨工具安装/搜索/审计技能**

面向 AI agents 与自动化脚本的 CLI 工具（agent-skill-manager），在 Claude Code、Codex、Cursor 等 21 个 provider 间统一安装、搜索、审计与组织 SKILL.md 技能；目录含 7,298 个技能、88 个仓库。所有命令支持 --json 与 --yes 实现非交互使用；提供常驻上下文 token 统计、重复与语义重叠审计、安装前安全扫描（shell 执行/网络访问/凭据暴露）、参考层 asm get 不安装即读取技能正文。MIT 许可，无账号与遥测。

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

- 跨 21 个 provider 的统一技能清单与重复审计
- 常驻上下文 token 统计与 residency 审计降级阶梯
- 安装前安全扫描（shell exec、网络访问、凭据暴露）
- asm get 参考层：读取技能正文且零常驻成本

## 适用场景

- 让 agent 通过 JSON 输出自主决定安装或移除技能
- 排查多个 agent 工具里重复、过期的已装技能
- 统计各工具技能占用的上下文 token 成本
- 安装前扫描第三方技能的安全风险

## 场景标签

 · 领域:开发者工具/AI agent 生态

## 证据(README 行号)

> L10: # CLI to install and manage agent skills
> L12: **agent-skill-manager** (`asm`) is a scriptable CLI built for AI agents and automation — install, search, audit, an
> L33: |**Providers**|21 providers (Agents, Claude Code, Pi, OpenCode, Codex, …)|

## 星数曲线

```mermaid
xychart-beta
    title "luongnv89/asm 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 974 --> 981
    line [975, 976, 977, 976, 977, 978, 979, 980, 980]
```

2026-11-20 975 → 2026-12-19 980（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `85b6cc38a108` · [字段定义](../../DATASET.md)*
