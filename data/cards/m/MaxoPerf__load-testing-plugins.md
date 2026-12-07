# MaxoPerf/load-testing-plugins

⭐ 22 · Java · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/MaxoPerf/load-testing-plugins) · [官网](https://www.maxoperf.com) · 组织维护

**面向 JMeter/k6/Gatling/Locust 的开源压测插件集**

为四大负载测试工具提供的 Apache-2.0 开源插件集合：覆盖 Locust 运行时控制、Gatling 吞吐量调节、四种工具的 LLM 流式指标（TTFT、tokens）、JMeter/k6 的 OAuth2 流程，以及 Locust/Gatling 的 gRPC 支持。插件不依赖 MaxoPerf 即可使用，无遥测上报；每个目录含独立 README、示例与支持版本说明，发布物附 SHA256SUMS 校验；specs/ 存放共享契约，testkit/ 为插件测试用 mock 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四款压测工具的 LLM 流式指标插件（TTFT、tokens）
- Locust/Gatling 运行中测试的实时控制（用户数、吞吐、属性）
- JMeter/k6 的 OAuth2 流程与 gRPC 插件
- 无遥测、可脱离 MaxoPerf 独立使用，发布物附 SHA256SUMS

## 适用场景

- 对 LLM 服务做流式响应压测并采集 TTFT/token 指标
- 压测运行中动态调整用户数与吞吐量
- 为 gRPC 服务编写 Locust/Gatling 负载测试

## 场景标签

 · 领域:测试/性能工程

## 证据(README 行号)

> L10: |`locust/llm`|LLM streaming (TTFT, tokens) for Locust|
> L13: |`gatling/llm`|LLM streaming for Gatling|

## 星数曲线

```mermaid
xychart-beta
    title "MaxoPerf/load-testing-plugins 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-12-03 22 → 2026-12-07 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `e7205364cd37` · [字段定义](../../DATASET.md)*
