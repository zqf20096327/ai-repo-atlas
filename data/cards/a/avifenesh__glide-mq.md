# avifenesh/glide-mq

⭐ 99 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/avifenesh/glide-mq) · [官网](https://www.glidemq.dev) · 个人维护

**给 Node.js 开发者提供带 AI 原语的 Valkey/Redis 消息队列**

基于 Valkey/Redis Streams 与 Rust NAPI 绑定（valkey-glide）的 Node.js 任务队列库。通过服务端函数（FUNCTION LOAD + FCALL）实现单次 RTT 完成当前任务并取下一个任务，键值带 hash-tag 以零配置支持集群。提供七项面向 LLM/agent 工作流的原语：用量与成本记录、token 流推送、人工审批挂起/恢复、模型回退链、TPM 限流、flow 级预算上限、自适应锁时长；另支持 DAG 工作流、cron 调度、死信队列、去重、压缩与 OpenTelemetry。生产运行需 Valkey 7.0+ 或 Redis 7.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次服务端调用（FCALL）完成当前任务并取下一个任务（1 RTT）
- 七项 AI 原语内建：成本跟踪、token 流、挂起/恢复、回退链、TPM 限流、预算上限、锁时长
- hash-tag 键实现零配置集群路由，Rust NAPI 客户端
- In-memory TestQueue/TestWorker 无需 Valkey 即可测试

## 适用场景

- 为 LLM 管道编排任务并按 job 记录 token 与成本
- 带人工审批环节的 agent 工作流（挂起等待、恢复执行）
- 后台异步任务与 cron 定时调度
- 多模型回退与 TPM/预算双重控制的任务处理

## 场景标签

 · 领域:后端基础设施/消息队列

## 证据(README 行号)

> L12: High-performance message queue for Node.js with first-class AI orchestration. Built on Valkey/Redis Streams with a 
> L58: ## AI-native primitives
> L60: Seven primitives for LLM and agent workflows, built into the core API.

## 星数曲线

```mermaid
xychart-beta
    title "avifenesh/glide-mq 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 96 --> 100
    line [97, 98, 99, 99]
```

2026-12-04 97 → 2027-01-02 99（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `9c4dfef89bce` · [字段定义](../../DATASET.md)*
