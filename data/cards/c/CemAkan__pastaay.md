# CemAkan/pastaay

⭐ 58 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/CemAkan/pastaay) · 个人维护

**Go 服务的混沌工程 SDK：按 YAML 策略注入故障**

以 Go SDK 形式嵌入服务的故障注入工具：通过拦截器对 HTTP、gRPC、Kafka、RabbitMQ、SQL、MongoDB、Redis 注入错误、延迟与丢连，可模拟 CPU/内存压力；策略以 YAML 定义并支持热重载，改配置无需重启服务。配套 pastaayctl CLI、Kubernetes Operator（CRD ChaosPolicy）、Argo CD GitOps 集成、GitHub Action，以及带实时遥测、拖拽策略构建器与 Apdex 弹性探针的 Web 控制台。含 AI SRE Copilot 供在应用前审阅生成的 YAML。需 Go 1.26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 HTTP/gRPC/Kafka/RabbitMQ/SQL/MongoDB/Redis 的原生故障注入拦截器
- YAML 策略热重载与 Kubernetes CRD 管理（ChaosPolicy）
- Web 控制台：实时遥测面板、拖拽策略构建器、Apdex 弹性探针
- OpenTelemetry 分布式追踪与 Prometheus 指标导出

## 适用场景

- 为 Go 微服务在上线前演练故障场景
- 通过 Argo CD 以 GitOps 方式管理混沌实验策略
- 在 CI/CD 流水线中执行带 SLA 保护的混沌实验
- 用控制台观测故障注入的实时影响面

## 场景标签

 · 领域:运维/可靠性工程

## 证据(README 行号)

> L3:  A Go SDK for injecting faults into handlers, drivers and message consumers.
> L90: * **AI SRE Copilot (Oracle):** Review generated YAML before applying it through the CLI or console.
> L97: * **Kubernetes Native:** Seamlessly manage chaos via Custom Resource Definitions (`ChaosPolicy`) powered by the Pas

## 星数曲线

```mermaid
xychart-beta
    title "CemAkan/pastaay 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-28"]
    y-axis "stars" 57 --> 60
    line [59, 58, 58]
```

2026-11-29 59 → 2026-12-28 58（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `23007e37018f` · [字段定义](../../DATASET.md)*
