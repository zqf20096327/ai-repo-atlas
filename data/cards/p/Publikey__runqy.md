# Publikey/runqy

⭐ 25 · Go · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Publikey/runqy) · [官网](https://runqy.com) · 组织维护

**面向 AI 工作负载的开源分布式任务队列，worker 可部署在任意机器**

由 Go 服务端加 Python SDK 组成的分布式任务队列：用 YAML 定义队列，worker 从 Git 拉取代码、自动安装依赖后处理任务；支持优先级路由、加密环境变量传密钥、批量入队、任务取消与归档，并提供排队位置、预计等待与各阶段耗时等可观测数据，可导出为 Prometheus 指标并驱动告警/自动扩缩。自带 Web 监控面板。运行需要 Redis 与 PostgreSQL。以脚本安装包、Docker 镜像、Go 源码编译三种方式分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- worker 可部署于本地、本地服务器或任意云机器，从 Git 自动拉取代码零手工部署
- YAML 定义队列，内置加密 secrets 传递
- 排队位置、预计等待与任务耗时明细，导出 Prometheus 指标并支持告警/自动扩缩
- Go 服务端 + Python SDK + CLI 三种使用入口

## 适用场景

- 将 GPU 推理任务分发到异构机器上的 worker 执行
- 搭建多步数据管道与 ETL 流程
- 事件驱动的 webhook 处理与定时任务
- 按优先级路由多队列任务并监控等待时间

## 场景标签

 · 领域:开发工具/任务调度基础设施

## 证据(README 行号)

> L5:  Open-source task queue for AI workloads. Deploy workers anywhere, from your laptop to the cloud.
> L26: 🐍 **Go server + Python SDK** — Robust Go server, familiar Python developer experience. Learn more →
> L286:  Built on asynq • Made with ❤️ for AI developers

## 星数曲线

```mermaid
xychart-beta
    title "Publikey/runqy 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-23 25 → 2026-12-22 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `48ccab54c425` · [字段定义](../../DATASET.md)*
