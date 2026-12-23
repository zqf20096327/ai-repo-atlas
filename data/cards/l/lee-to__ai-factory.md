# lee-to/ai-factory

⭐ 1,185 · JavaScript · 推送 2026-12-22 · [GitHub](https://github.com/lee-to/ai-factory) · [官网](https://aif.cutcode.dev) · 个人维护

**一条命令为 AI 编程代理配置技能、提示与工作流**

以 npm 全局包形式分发的 CLI 工具：运行 ai-factory init 后经交互向导或命令行参数，为指定的 AI 编程代理安装相关技能、配置 MCP 服务器并写入项目配置。内置 spec-driven 开发流程（explore/grounded/plan/fix/implement/evolve 等 slash 命令）、质量门结果输出、安全扫描与技能演化机制；技能也可经 skills.sh 单独安装（仅技能文件，不含 CLI 与 MCP 自动配置）。面向使用各类 AI 编程代理的开发者，与具体语言/框架无关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装技能并配置多代理集成与 MCP 服务器
- spec-driven 工作流：explore、grounded、plan、fix、implement、evolve 等命令
- 质量门输出机器可读的 aif-gate-result 摘要（verify/review/security/rules）
- 经 skills.sh 可单独安装 aif-* 技能，支持 --global 全局使用

## 适用场景

- 为多个 AI 编程代理统一配置项目技能与 MCP 集成
- 在 AI 辅助开发中采用规格驱动的计划式工作流
- 复用社区技能生态或生成自定义技能

## 场景标签

 · 领域:开发者工具/AI 编程工作流

## 证据(README 行号)

> L19: **One command. Full AI-powered development environment.**
> L29: - **Spec-driven development** — AI follows plans, not random exploration. Predictable, resumable, reviewable
> L32: - **Multi-agent support** — Claude Code, Cursor, Devin CLI, Devin Desktop (formerly Windsurf), Roo Code, Kilo Code,

## 星数曲线

```mermaid
xychart-beta
    title "lee-to/ai-factory 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 1163 --> 1187
    line [1165, 1166, 1167, 1168, 1170, 1171, 1170, 1171, 1172, 1174, 1178, 1179, 1180, 1181, 1182, 1184, 1183, 1185, 1185]
```

2026-11-24 1,165 → 2026-12-23 1,185（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0e30b21d0315` · [字段定义](../../DATASET.md)*
