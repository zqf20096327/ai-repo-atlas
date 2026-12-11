# AlmogBaku/visual-plan

⭐ 47 · JavaScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/AlmogBaku/visual-plan) · 个人维护

**为 coding agent 生成单页交互式可视化设计方案的 skill**

一个面向 Claude Code、Codex 等编程 agent 的 Agent Skill：将一次变更的设计写成单个自包含 HTML 页面，包含可缩放缩放的设计地图、以控件形式呈现的待决决策、可标注评论与红线编辑、以及发送与锁定机制；实现计划在锁定后才另行生成。页面由子 agent 构建以免污染主会话上下文，输出经 ASD-STE100 简化技术英语与 lint 检查。安装依赖 skills CLI 或 git clone，运行仅需 Node.js，解析器 js-yaml 已内联。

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

- 输出单个自包含 plan.html，无构建、无框架、无外部请求
- 决策以控件呈现，用户作答后发送回 agent，全部答复后才能锁定
- 页面构建在内置子 agent 上下文中完成，主会话只收到路径与待决决策
- 提供 reviewer 版页面（--reviewer）供代码评审人一读

## 适用场景

- 在 agent 会话中设计一次变更时，用可视化页面替代长文本计划
- 让代码评审人通过一页 brief 快速了解变更设计
- 把开放决策集中呈现给用户作答，再进入实现计划阶段

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Agent Skill
> L18: yours are buried on page 7. **visual-plan** is an agent skill that writes the design for one change as a
> L43: ```bash

## 星数曲线

```mermaid
xychart-beta
    title "AlmogBaku/visual-plan 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 23 --> 49
    line [25, 26, 27, 28, 29, 40, 41, 42, 43, 46, 47, 47]
```

2026-11-12 25 → 2026-12-11 47（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b2cd3b19bbc0` · [字段定义](../../DATASET.md)*
