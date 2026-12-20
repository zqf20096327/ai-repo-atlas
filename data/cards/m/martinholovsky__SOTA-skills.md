# martinholovsky/SOTA-skills

⭐ 34 · Python · CC-BY-4.0 · 推送 2026-12-19 · [GitHub](https://github.com/martinholovsky/SOTA-skills) · [官网](https://probably.group) · 个人维护

**为 AI 编码助手提供 43 项工程实践技能库，含构建与审计两种模式**

一组加载给 AI 编码助手的工程规则库，覆盖安全、架构、API、数据库、测试、运维及 10 种语言共 43 个技能。工作时路由器按任务把提示映射到对应技能，仅加载所需规则文件，并在每轮重申规则、在收尾前复核。支持 BUILD 与 AUDIT 两种模式与 7 个 slash 命令。作者给出加载库前后最佳实践覆盖率从约 59% 升至约 98% 的测量数据；在 Claude Code 上为原生插件，其他 agent 可获得技能但无每轮提醒。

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

- 43 个技能（351 个文件，约 95k 行）覆盖安全、架构、API、数据库、测试与运维及 10 种语言
- sota 路由器按任务自动映射技能，规则按需加载并在每轮提示中重申
- 7 个 slash 命令，含 /sota-audit 与 /sota-deep-audit 代码审计
- 可克隆安装并支持 Codex、Copilot、Cursor、Gemini CLI 等其他 agent

## 适用场景

- 让 AI 编码助手在写代码时遵循测试、输入校验、TLS 配置等工程规范
- 对现有代码库按库中规则逐项审计并给出严重度与修复建议
- 夜间无人值守场景下自动整理仓库并记录每项决策

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L9:  SOTA Engineering Skills — 40+ Claude Code skills to build and audit software at state-of-the-art practices
> L16: How it works: a plain prompt is routed automatically — the sota router maps the task to skills, only the matching r
> L30:  Native on Claude Code; other agents get the skills but not the per-turn reminder, and no lift

## 星数曲线

```mermaid
xychart-beta
    title "martinholovsky/SOTA-skills 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-19", "2026-12-20"]
    y-axis "stars" 27 --> 35
    line [28, 29, 30, 31, 32, 33, 34, 34]
```

2026-11-21 28 → 2026-12-20 34（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3afcc4aa4750` · [字段定义](../../DATASET.md)*
