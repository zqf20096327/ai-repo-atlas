# martinholovsky/SOTA-skills

⭐ 35 · Python · CC-BY-4.0 · 推送 2026-12-22 · [GitHub](https://github.com/martinholovsky/SOTA-skills) · [官网](https://probably.group) · 个人维护

**给 AI 编码代理加载工程最佳实践规则的技能库**

为 Claude Code、Codex、Gemini CLI 等 AI 编码代理提供 43 个技能（352 个文件）的工程规则库，覆盖安全、架构、API、数据库、测试与运维，含十种语言专属技能。任务经 sota router 自动映射到对应技能并按需加载，支持 BUILD（构建）与 AUDIT（审计）两种模式，规则在每轮提示中重申以在长会话中保持生效。通过 Claude Code 插件市场或脚本安装到本地，作者称加载后最佳实践覆盖率从约 59% 升至约 98%（README 自报数据）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 43 个技能覆盖安全/架构/API/数据库/测试/运维与 10 种语言
- sota router 按任务自动路由，仅加载所需规则文件
- BUILD 与 AUDIT 双模式及 7 个斜杠命令（含 /sota-deep-audit）
- 规则每轮重申的提示路由机制，支持多代理目标安装

## 适用场景

- 让编码代理按工程规范写新代码
- 对既有仓库逐项审计代码质量与安全隐患
- 无人值守的会话式任务续作与收尾归档

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L12: a library of engineering rules that your assistant (Claude Code, Codex, Gemini CLI and others)
> L16: How it works: a plain prompt is routed automatically — the sota router maps the task to skills, only the matching r
> L30:  Native on Claude Code; other agents get the skills but not the per-turn reminder, and no lift

## 星数曲线

```mermaid
xychart-beta
    title "martinholovsky/SOTA-skills 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 28 --> 36
    line [29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-24 29 → 2026-12-23 35（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `80ed9737227e` · [字段定义](../../DATASET.md)*
