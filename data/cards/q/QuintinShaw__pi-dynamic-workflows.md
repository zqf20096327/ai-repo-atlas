# QuintinShaw/pi-dynamic-workflows

⭐ 621 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/QuintinShaw/pi-dynamic-workflows) · [官网](https://quintinshaw.github.io/pi-dynamic-workflows/) · 个人维护

**给 Pi 编码代理增加多子代理动态编排工作流的扩展包**

面向 Pi 编码代理的扩展包：把一个请求转成 JavaScript 编排脚本，通过 agent/parallel/pipeline/phase 等运行时函数将任务分发到隔离的子代理会话，支持按 small/medium/big 分层或指定 provider/model 路由、git worktree 隔离、日志化断点续跑与 token/成本统计。提供 /workflows 交互导航、5 个内置工作流（deep-research、code-review 等）、关键词触发与 /ultracode 常开模式。通过 npm 安装，需在 Pi 环境中运行。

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

- JavaScript 编排脚本：agent/parallel/pipeline/verify/judgePanel 等运行时函数
- 最多 16 并发/1000 总量子代理，支持 git worktree 分支隔离
- 日志化断点续跑（prefix 与 replay-completed 两种恢复模式）
- 逐会话记录真实 token 与成本，支持 run/phase/agent 预算

## 适用场景

- 对整个代码库的路由做缺失鉴权检查等范围较大的审计
- 多视角代码评审与对抗式评审
- 大型重构拆分给并行子代理执行
- 带来源核验与引用的深度研究

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L1: pi-dynamic-workflows turns one prompt into a routed, resumable, cross-checked fleet of Pi subagents
> L11: Turn one request into a JavaScript orchestration script that fans work out across isolated subagents, routes each t
> L20: pi install npm:@quintinshaw/pi-dynamic-workflows

## 星数曲线

```mermaid
xychart-beta
    title "QuintinShaw/pi-dynamic-workflows 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 593 --> 624
    line [596, 597, 595, 596, 602, 604, 605, 606, 605, 608, 611, 612, 611, 612, 615, 619, 621, 622, 621, 620, 621]
```

2026-11-17 596 → 2026-12-16 621（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `1c489db3fb5f` · [字段定义](../../DATASET.md)*
