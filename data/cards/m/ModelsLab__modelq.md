# ModelsLab/modelq

⭐ 21 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/ModelsLab/modelq) · 组织维护

**给 ML 推理任务做调度排队的 Python 任务队列库**

基于 Redis 与线程的轻量 Python 任务队列库，用于调度机器学习推理类后台任务。提供装饰器注册任务、自动/手动重试、超时与取消、流式结果、进度上报、任务历史保留，以及 Pydantic 输入输出校验；可通过单条命令把已注册任务自动暴露为 FastAPI 驱动的 REST 端点，并附 CLI 管理 worker、队列状态与清理。README 自称定位为 ML 工作负载场景下 Celery 的替代方案，由 Modelslab 团队维护，MIT 许可。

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

- 任务自动暴露为 REST API 端点（FastAPI + Swagger 文档）
- Redis 队列 + 线程实现非阻塞并发，支持重试、超时与任务取消
- 预处理器/后处理器中间件与任务生命周期钩子
- CLI 管理 worker 启动、队列查看/清理及 worker 资源信息

## 适用场景

- 为 ML 推理任务搭建后台队列与 worker 执行
- 不写 Web 代码就把 Python 任务发布成 HTTP API
- 长耗时任务需要进度上报、取消与流式输出的场景

## 场景标签

 · 领域:MLOps/任务调度

## 证据(README 行号)

> L20: ModelQ is a lightweight Python library for scheduling and queuing machine learning inference tasks. It's designed a
> L41: * 💃 Redis-based task queueing

## 星数曲线

```mermaid
xychart-beta
    title "ModelsLab/modelq 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fc9e1af3a0a0` · [字段定义](../../DATASET.md)*
