# archid21/rightsize

⭐ 58 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/archid21/rightsize) · [官网](https://aivalue.blog/rightsize) · 个人维护

**Claude Code 插件：为每个提示自动选模型与投入级以控制成本**

以 Claude Code 插件形式安装的成本控制工具：通过 hook 用低投入的 Sonnet 为每个提示评级，再决定保持原模型、调整 effort、临时切到 Opus 做审查，或将常规任务交给更便宜模型的 helper subagent；每回合记录失败/纠正/👍👎 以暂停失准的路由，并监控缓存保热与上下文填充，提示或执行 compact。要求 Claude Code 2.1.287+ 与 Claude 订阅或 API key；评级调用自身的成本会计入报告。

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

- 按提示自动路由到更便宜模型，仅在卡住时中途提升 effort
- 每次选择留日志并按工作类型/模型评分学习，失准路由自动暂停
- 缓存保热与上下文填充监控，Compact Now / Save Handoff 可控执行
- /rightsize report 报告实测节省、花费与自身的评级调用成本

## 适用场景

- 用 Opus 起会话时把常规任务降级到便宜模型以延长用量额度
- 已在用 Sonnet 时为代码审查临时切到 Opus 一回合
- 管理长会话的缓存保热与上下文压缩时机
- 查看一段时间的实测节省并获取设置建议

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: rightsize is a Claude Code plugin. It sends each prompt to the cheapest model and effort that does the job, raises e
> L55: 1. **Rate.** When you send a prompt, a hook asks Sonnet at low effort what kind of work it is and which models woul

## 星数曲线

```mermaid
xychart-beta
    title "archid21/rightsize 星数(近 16 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 17 --> 61
    line [20, 27, 34, 40, 43, 45, 46, 48, 49, 52, 53, 54, 55, 56, 58, 58]
```

2026-11-14 20 → 2026-12-06 58（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b9e6944f4666` · [字段定义](../../DATASET.md)*
