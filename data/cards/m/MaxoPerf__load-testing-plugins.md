# MaxoPerf/load-testing-plugins

⭐ 22 · Java · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/MaxoPerf/load-testing-plugins) · [官网](https://www.maxoperf.com) · 组织维护

**面向 JMeter/k6/Gatling/Locust 的开源负载测试插件集**

MaxoPerf 发布的一组 Apache-2.0 负载测试插件，覆盖 JMeter、k6、Gatling、Locust、Selenium 与 Playwright。功能包括：动态轮换 JSON 字段与公共响应 ID 的自动关联、通过本地 AI runtime 校验 HTTP 响应、LLM 流式指标采集（TTFT、tokens）、OAuth2 流程、gRPC 支持，以及运行中测试的实时控制（调整用户数/吞吐量）。插件不依赖 MaxoPerf 平台即可工作，无遥测回传；各子目录含独立 README、安装步骤与示例，发布物附带 SHA256SUMS 校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种负载测试工具（JMeter/k6/Gatling/Locust）的 correlation 与 llm 插件
- LLM 流式指标采集（TTFT、tokens）
- 通过本地 AI runtime 校验 HTTP 响应
- 插件独立于 MaxoPerf 运行，无遥测无回传

## 适用场景

- 在 k6/JMeter/Gatling/Locust 中复用动态轮换字段与响应 ID 做关联
- 对 LLM 接口做流式性能压测并统计 TTFT 与 tokens
- 用本地 AI runtime 自动校验压测中的 HTTP 响应
- 在运行中的 Locust/Gatling 测试里实时调整用户数与吞吐量

## 场景标签

 · 领域:软件测试/性能工程

## 证据(README 行号)

> L3: Apache-2.0 plugins for Apache JMeter, k6, Gatling, Locust, Selenium and Playwright. They work without
> L12: |`k6/ai-runtime`|Check HTTP responses through a local AI runtime in k6|
> L21: |`locust/llm`|LLM streaming (TTFT, tokens) for Locust|

## 星数曲线

```mermaid
xychart-beta
    title "MaxoPerf/load-testing-plugins 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-26"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-12-03 22 → 2026-12-26 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e10b41042cdb` · [字段定义](../../DATASET.md)*
