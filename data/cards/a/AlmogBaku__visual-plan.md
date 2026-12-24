# AlmogBaku/visual-plan

⭐ 47 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/AlmogBaku/visual-plan) · 个人维护

**让编码 Agent 把变更设计生成为可交互决策页面的技能**

一个面向编码 Agent（Claude Code、Codex 等）的 agent skill：把一次变更的设计写成单个自包含 HTML 页面，包含可缩放的设计地图、以控件形式呈现的待决事项、评论与红线编辑，用户作答后回传给 Agent 并锁定设计；实现计划（任务/文件/测试）在锁定后另写。页面由 subagent 在独立上下文中生成并经 STE 语言 lint 检查；运行仅需 Node.js，无 npm install，提供打包脚本与仅监听 127.0.0.1 的本地回传服务器。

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

- 单文件自包含 plan.html 输出：无构建、无框架、无需联网
- 开放决策以控件呈现，选项含建议与代价/收益说明，锁定需用户确认
- subagent 构建页面，YAML/HTML/lint 过程不进入主会话上下文
- 内置 STE 语言 lint、页面体积追踪与 --reviewer 审阅版输出

## 适用场景

- 在编码 Agent 会话中把 10 页文本计划变成一页可视设计
- 与 Agent 逐条确认开放决策后锁定设计再写实现计划
- 为代码审阅者生成一读即懂的变更简报

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Agent Skill
> L18: yours are buried on page 7. **visual-plan** is an agent skill that writes the design for one change as a
> L53: For Codex and other agents, clone it wherever your agent loads skills from. The entry point is `SKILL.md`.

## 星数曲线

```mermaid
xychart-beta
    title "AlmogBaku/visual-plan 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-24"]
    y-axis "stars" 28 --> 48
    line [29, 40, 41, 42, 43, 46, 47, 47]
```

2026-11-25 29 → 2026-12-24 47（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4a1852b5c259` · [字段定义](../../DATASET.md)*
