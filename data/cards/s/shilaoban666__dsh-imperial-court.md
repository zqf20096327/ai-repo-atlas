# shilaoban666/dsh-imperial-court

⭐ 3 · JavaScript · MIT · 推送 2026-11-14 · [GitHub](https://github.com/shilaoban666/dsh-imperial-court) · [官网](https://shilaoban666.github.io/dsh-imperial-court/) · 个人维护 · 中文 README

**DSH 多工具协作插件：一家 AI 工具拟方案、另一家审、批红才合并**

一个 DeepSeek Harness（DSH）原生插件，把本机的 Claude Code、Codex、DSH 本体等 CLI 工具按唐代官制编排：中书省拟方案、门下省换一家工具审议并封驳、六部按依赖并行执行、御史巡查复核，结果落在隔离的 git worktree 分支上，用户批准后才合并。含丞相府 Router–Worker 调度（确定式逻辑、不耗 token）、token/金额记账、预算超支停朝。运行依赖 DSH、Node 20+ 与 git；插件自身不调模型，模型调用走用户安装的各家 CLI。README 注明真机验证到急递流程为止。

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

- 跨工具交叉审查：拟旨与审议由不同工具承担，审议失败即不放行
- 每道任务在独立 git worktree 分支执行，批红前不改动原目录
- 丞相府 Router 拆单、分拣、排队，调度为确定式逻辑、不耗 token
- 国库逐次记录 token、缓存命中与金额，支持拨款与月度预算

## 适用场景

- 让两家不同的 AI CLI 互相审查代码改动后再合并
- 一次交办一批开发任务并按依赖并行办理
- 控制 AI 编码任务的 token 花费与预算

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L23: 一个 AI 工具自己写、自己审，等于没审。**三省六部**是一个 DeepSeek Harness（DSH） 原生插件：把你本机装着的 **Claude Code、Codex、WorkBuddy 和 DSH 本体**按唐朝官制排成
> L103: **1. 安装**（需要 DSH，以及 Node 20+ 与 git）

## 星数曲线

```mermaid
xychart-beta
    title "shilaoban666/dsh-imperial-court 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0c639b652c30` · [字段定义](../../DATASET.md)*
