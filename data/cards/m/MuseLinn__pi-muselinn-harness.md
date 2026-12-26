# MuseLinn/pi-muselinn-harness

⭐ 19 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/MuseLinn/pi-muselinn-harness) · [官网](https://muselinn.github.io/pi-muselinn-harness/) · 个人维护 · 中文 README

**为 Pi 编码 agent 提供并行子代理与执行控制的编排扩展**

作为 Pi 编码 agent 的扩展包，添加并发子代理（Swarm）、目标预算与队列、计划评审、18 级权限策略链、暂停与转向控制、后台与 cron 任务、16 事件生命周期钩子、技能发现及盒式 TUI。编排层不直接产出模型输出，而是管理子代理会话的派发、审批与恢复。安装方式为 pi install（npm 或 git），要求 pi >= 1.4.0（推荐 >= 1.8.0）、Node 24/26，在 macOS/Ubuntu/Windows 经 CI 测试；升级自 ≤0.7.4 需移除旧伴随扩展。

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

- Swarm 并发子代理：worker 池 max_concurrency 上限、30 分钟超时、后台运行与转录记录
- 18 级权限策略链：破坏性命令正则识别、敏感文件拦截、会话级审批指纹
- 计划模式：先评审后执行，Write/Edit 受限于计划文件
- Kimi Code 风格的钩子引擎与盒式 TUI，16 事件全覆盖

## 适用场景

- 在编码任务中并行派发多个探索子代理并汇总结果
- 给子代理的文件写入与 bash 命令加权限审批闸门
- 用目标与预算控制长任务的 token/轮次/时长消耗
- 用 cron 定时触发 agent 提示词任务

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Add concurrent subagents, goal budgets, plan review, and tool permissions to the Pi coding agent in one install.
> L5: Running a coding agent on a larger task means juggling parallel investigations, keeping their output from filling th

## 星数曲线

```mermaid
xychart-beta
    title "MuseLinn/pi-muselinn-harness 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `31adbf7b0a03` · [字段定义](../../DATASET.md)*
