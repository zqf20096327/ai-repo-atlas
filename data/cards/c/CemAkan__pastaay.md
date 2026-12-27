# CemAkan/pastaay

⭐ 58 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/CemAkan/pastaay) · 个人维护

**Go 应用的混沌工程 SDK：注入故障并观测系统韧性**

面向 Go 服务的混沌工程工具包：以 SDK 形式在 HTTP、gRPC、Kafka、RabbitMQ、SQL、MongoDB、Redis 等拦截器上注入延迟、错误、资源压力等故障，策略由 YAML 定义并支持热重载。配套 pastaayctl CLI、Kubernetes Operator（CRD ChaosPolicy）、Argo CD GitOps 流程、GitHub Action，以及带实时遥测网格、拖拽策略构建器和 Apdex 韧性探测的 Web 控制台。内置 AI SRE Copilot（Oracle）用于生成并复核 YAML 策略。安装要求 Go 1.26+，示例提供 Docker Compose 集成栈。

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

- 七类协议/组件的通用故障注入拦截器与 CPU/内存压力模拟
- YAML 策略热重载，改配置无需重启服务
- Kubernetes Operator + Argo CD GitOps + GitHub Action 流水线集成
- Web 控制台：拖拽策略构建、Prometheus 遥测面板、Apdex 韧性探测

## 适用场景

- 给 Go 微服务注入故障验证容错与降级逻辑
- 在 CI/CD 流水线中执行带 SLA 保护的混沌实验
- 通过 Kubernetes CRD 在集群内统一管理混沌策略
- 用控制台实时监控故障注入率与服务韧性得分

## 场景标签

 · 领域:云原生/可靠性测试

## 证据(README 行号)

> L3:  A Go SDK for injecting faults into handlers, drivers and message consumers.
> L90: * **AI SRE Copilot (Oracle):** Review generated YAML before applying it through the CLI or console.

## 星数曲线

```mermaid
xychart-beta
    title "CemAkan/pastaay 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-27"]
    y-axis "stars" 57 --> 60
    line [59, 58, 58]
```

2026-11-28 59 → 2026-12-27 58（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `fd1ca9ffbf56` · [字段定义](../../DATASET.md)*
