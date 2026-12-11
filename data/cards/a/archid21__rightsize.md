# archid21/rightsize

⭐ 58 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/archid21/rightsize) · [官网](https://aivalue.blog/rightsize) · 个人维护

**为 Claude Code 做模型路由与用量成本控制的插件**

以 Claude Code 插件形式安装，按提示词类型把请求发送到更便宜的模型或更低 effort：例行任务交给 Haiku/Sonnet 子代理，代码审查类任务切换到 Opus 一轮后再切回；turn 中出现失败循环或测试不通过时才提升 effort。它记录每次选择与成本，按 👍/👎 反馈暂停频繁失误的路由，管理缓存保温与上下文压缩时机，并提供 /rightsize report 等命令查看节省与开销。需要 Claude Code 2.1.287+ 与订阅或 API key，compact 文本还需 python3。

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

- 按任务类型自动路由到 Haiku/Sonnet/Opus 并调节 effort
- 基于失败与反馈的路由评分，频繁失误的路由被暂停
- 缓存保温与上下文压缩提示，支持 Save Handoff 交接文本
- through /rightsize report/optimize 提供成本报告与设置建议

## 适用场景

- 在 Claude Code 中减少 Opus 用量消耗、延长订阅额度
- 让代码审查自动使用更强模型、例行编辑用更便宜模型
- 跟踪 AI 编程会话的每项成本并按数据调整设置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: rightsize is a Claude Code plugin. It sends each prompt to the cheapest model and effort that does the job, raises e
> L55: 1. **Rate.** When you send a prompt, a hook asks Sonnet at low effort what kind of work it is and which models woul

## 星数曲线

```mermaid
xychart-beta
    title "archid21/rightsize 星数(近 16 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-11"]
    y-axis "stars" 17 --> 61
    line [20, 27, 34, 40, 43, 45, 46, 48, 49, 52, 53, 54, 55, 56, 58, 58]
```

2026-11-14 20 → 2026-12-11 58（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `994b4757a9c4` · [字段定义](../../DATASET.md)*
