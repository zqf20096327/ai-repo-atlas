# Tak-ai1/qualify-first

⭐ 3 · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Tak-ai1/qualify-first) · [官网](https://github.com/Tak-ai1/qualify-first#readme) · 个人维护

**让 Claude Code 先理解项目再写代码的技能**

一个 Claude Code 技能/插件，以 Markdown 形式为 AI 编码流程加入前置需求梳理：六阶段工作流（Framing、Audit、Options、Priorities、Architecture、Delivery plan），每阶段批量提问并记录答案，产出 ADR、风险登记表、MoSCoW 待办与交付计划；所有声明强制标注 [FACT]/[ASSUMPTION]/[REC]，在用户输入解锁短语前禁止写代码。提供 lite 模式（单文件）。安装为 Claude Code 插件或复制到 skills 目录，无依赖无脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六阶段结构化提问循环，答案记录进 Markdown 文件
- 构建门控：输入解锁短语前不产出代码
- ADR、风险登记表（P×I 评分）、MoSCoW 优先级产出
- 00-summary.md 支持跨会话恢复进度

## 适用场景

- 新项目开工前梳理需求与架构决策
- 在现有代码库上做变更前的审计与盘点
- 团队协作中把 AI 产出的决策文件纳入 PR 评审

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Claude Code skill
> L78: No dependency, no script, nothing to run.

## 星数曲线

```mermaid
xychart-beta
    title "Tak-ai1/qualify-first 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `5280ca285af9` · [字段定义](../../DATASET.md)*
