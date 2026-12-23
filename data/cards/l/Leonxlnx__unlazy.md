# Leonxlnx/unlazy

⭐ 4,739 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Leonxlnx/unlazy) · 个人维护

**给 AI agent 立完成纪律的技能：任务分层与可执行验收门**

以 SKILL.md 形式分发给 AI agent 的「防偷懒」技能，核心是 Depth Tree 方法：把任务拆 N 层并让每个叶节点获得整任务的完整时间预算。配套 Node 脚本 gate-check.mjs 实现「验收账本」机制：CHECK/EXPECT 命令门、审批记录、--reverify 重验、定义指纹绑定，支持作用域化多上下文编排与并行调度；可选安装 Claude Code Stop hook，在门未满足时阻止会话结束。需要 Node 16+，无第三方运行时依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Depth Tree 方法：叶节点继承整任务时间预算
- 可执行验收门：exit 0 + EXPECT 匹配 + SHA-256 定义指纹证据
- 作用域化编排：OWNS 路径租约协调、滚动分发、可选 --jobs 并行
- 可选 Claude Code Stop hook 与审批存储边界

## 适用场景

- 让 agent 执行大型重构并逐层验证迁移路径
- 多上下文并行开发时协调叶子任务与文件所有权
- 在 Claude Code 会话中阻止未完成验收的工作提前收尾

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Completion discipline for substantial AI-agent work, backed by runnable gates.**
> L34: The core is SKILL.md. The checker and optional hook require Node 16 or newer and use no third-party runtime package

## 星数曲线

```mermaid
xychart-beta
    title "Leonxlnx/unlazy 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4424 --> 4767
    line [4452, 4458, 4488, 4494, 4499, 4503, 4517, 4533, 4543, 4556, 4565, 4570, 4584, 4586, 4601, 4605, 4612, 4615, 4616, 4625, 4656, 4688, 4699, 4711, 4717, 4731, 4739]
```

2026-11-24 4,452 → 2026-12-23 4,739（+287）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d81afb13bc7c` · [字段定义](../../DATASET.md)*
