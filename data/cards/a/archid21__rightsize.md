# archid21/rightsize

⭐ 58 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/archid21/rightsize) · [官网](https://aivalue.blog/rightsize) · 个人维护

**Claude Code 插件：按提示词自动选模型与投入档位以控制成本**

以 Claude Code 插件形式安装，用 hook 在每次提交前由 Sonnet 低投入评级，据结果保留原模型、调整 effort、单轮切换到 Opus 评审或把例行任务交给更便宜的 Haiku/Sonnet 子代理；每轮结束后记录返工、失败测试与用户反馈并对路由打分，持续失手的路由会被暂停。同时管理缓存保温与上下文压缩，提供 /rightsize report、optimize 等命令。需要 Claude Code 2.1.287+ 与订阅或 API key；Python3 仅影响 handoff 文本生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Sonnet 低投入评级 + 路由决策（保留/调 effort/单轮 Opus/子代理交接）
- 按 👍/👎、返工与失败测试对路由打分并暂停失手路由
- 缓存保温与上下文压缩提醒，报告计入自身评级调用成本
- watch-only 模式可先只评分不改行为

## 适用场景

- 从 Opus 起步、希望例行任务走更便宜模型降低用量消耗
- 希望代码评审自动用更强模型跑一轮
- 接近 Pro/Max 的 5 小时或每周用量窗口时更省地使用额度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Claude Code
> L9: rightsize is a Claude Code plugin. It sends each prompt to the cheapest model and effort that does the job, raises e

## 星数曲线

```mermaid
xychart-beta
    title "archid21/rightsize 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-23"]
    y-axis "stars" 47 --> 60
    line [48, 49, 52, 53, 54, 55, 56, 58, 59, 58, 59, 58]
```

2026-11-24 48 → 2026-12-23 58（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d9cf32349429` · [字段定义](../../DATASET.md)*
