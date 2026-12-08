# AlmogBaku/visual-plan

⭐ 46 · JavaScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/AlmogBaku/visual-plan) · 个人维护

**把一次变更设计生成为交互式 HTML 决策页的 Agent skill**

一个面向编码 Agent（Claude Code、Codex 等）的 skill：在用户设计一次变更时，由子代理将目标设计写为单个自包含 plan.html，包含可缩放的设计地图、以控件形式呈现的待决决策、可选中批注/红线编辑的审阅栏，以及发送与锁定机制；锁定后才写实施计划。输出经 ASD-STE100 简化技术英语 lint 检查，仅需 Node.js 运行打包脚本，依赖 js-yaml 已随包内置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可缩放设计地图：总览图逐级点击进入细节
- 待决决策以控件呈现，用户作答/批注/编辑后回传 Agent 并锁定
- 子代理构建页面，页面内容不进入主会话上下文
- 输出为单个自包含 plan.html，无需构建或框架

## 适用场景

- 让编码 Agent 生成一次变更的可交互设计方案页
- 在页面上回答开放决策并把批注回传给 Agent
- 锁定设计后再让 Agent 编写任务/文件/测试的实施计划

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: yours are buried on page 7. **visual-plan** is an agent skill that writes the design for one change as a
> L20: controls on the part they change, and a lock. The implementation plan (tasks, files, tests) comes after
> L53: For Codex and other agents, clone it wherever your agent loads skills from. The entry point is `SKILL.md`.

## 星数曲线

```mermaid
xychart-beta
    title "AlmogBaku/visual-plan 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-08"]
    y-axis "stars" 21 --> 48
    line [23, 25, 26, 27, 28, 29, 40, 41, 42, 43, 46, 46]
```

2026-11-08 23 → 2026-12-08 46（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `be81d7e579d2` · [字段定义](../../DATASET.md)*
