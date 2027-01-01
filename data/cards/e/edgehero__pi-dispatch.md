# edgehero/pi-dispatch

⭐ 206 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**自托管控制平面：在自己机器上按预算与策略批量运行编码 Agent**

围绕 pi 编码代理的调度层：按计划、issue 标签或评论触发作业，在 Docker 容器内运行，支持每日/每周/每月及单作业支出限额、单作业隔离沙箱与受控网络访问，工作产出停在提议变更等待人工合并，可选第二个代理做审查。通过 Web 控制台查看队列、运行状态与花费，支持多机共享队列与统一预算。安装方式含安装脚本、npx、npm 手动安装；需 Docker 与 Node.js 22.19+，MIT 许可，代理调用模型的费用由用户向 AI 提供方支付。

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

- 按日/周/月及单作业的支出限额，超限作业在启动前被拒绝
- 每个作业一个一次性密封容器，仅访问允许的网络地址
- 三级参与模式（在环/近环/离环）与 zero-touch 统计
- 多机共享作业队列、统一预算与一键全局停止

## 适用场景

- 夜间定时整理代码库、更新报告、分拣新 issue
- 给 issue 打标签后自动生成修复提案
- 多个项目共享一个队列、预算和监控页面
- 在自建服务器上后台并行运行多个编码代理

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L7: pi-dispatch runs the pi coding agent for you, on your own computer or server. You say
> L165: pi-dispatch looks after the agents and does not direct them: it adds no agent of its own, does not plan the work, 
> L205: pi has no job queue, no concurrency control, no spend limit and, by its own README, no permission system. pi-dispa

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-25", "2027-01-01"]
    y-axis "stars" 200 --> 207
    line [201, 202, 203, 202, 203, 204, 205, 206, 206]
```

2026-12-03 201 → 2027-01-01 206（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `94ced1e8003e` · [字段定义](../../DATASET.md)*
