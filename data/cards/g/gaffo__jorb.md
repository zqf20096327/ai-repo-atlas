# gaffo/jorb

⭐ 17 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/gaffo/jorb) · [官网](https://pkg.go.dev/github.com/gaffo/jorb) · 个人维护

**给 Go 开发者的单机批处理/工作流引擎**

面向 Go 的单机工作流系统，定位为分布式方案（消息队列+多节点）之外的选择：按状态组织任务步骤，提供每步并发控制、AIMD 自适应限速（遇 429/限流错误乘性退避、成功后加性恢复）、每步超时并路由到 FailState、JSONL 增量追加与周期性全量 checkpoint 以支持停止后重启。通过 go get 安装，单元测试与 examples/aimd 提供示例。README 声明处于 alpha 阶段，按破坏性变更发 v0.0.x 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AIMD 自适应限速器：限流错误退避 ×0.5，成功后按 IncreaseInterval 加性恢复
- 每状态可配置并发数、RateLimit 与超时（超时路由到 FailState）
- JsonSerializer 增量 JSONL 追加 + 周期性 checkpoint，支持随时停止重启
- KickRequest 支持从一步派生新 job 以 fork 工作流

## 适用场景

- 在单机上跑复杂批处理/ETL 流水线而不引入消息队列与多节点
- 批量调用带限流的 API（示例即 AIMD 限速调用）
- 长任务中断后从 checkpoint 恢复继续跑
- 代码批量修改类工作流：checkout、修改、提交、试构建、按结果分叉状态

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Jorb is a Concentrated (as opposed to Distributed) workflow system. Single computers are BIG and FAST these days.
> L7: Jorb is that system for golang.

## 星数曲线

```mermaid
xychart-beta
    title "gaffo/jorb 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-09 17 → 2026-12-10 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `f760da99d260` · [字段定义](../../DATASET.md)*
