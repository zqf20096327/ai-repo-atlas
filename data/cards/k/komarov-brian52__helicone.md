# komarov-brian52/helicone

⭐ 436 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/komarov-brian52/helicone) · [官网](https://komarov-brian52.github.io/helicone/) · 个人维护

**给工程团队的 LLM 应用可观测层：请求日志与提示词追踪**

README 将 Helicone 描述为面向 LLM 应用的可观测性层，提供请求日志、提示词追踪与 API 流量监控，运行形态为 Windows 10/11 本地代理。工作流程为：将 SDK base URL 指向本地代理并设置 Helicone-Auth 头；通过实时请求日志、trace 视图查看完整提示词、响应与 token 数；支持按自定义属性过滤、按属性设速率限制、导出 CSV、成本告警。L59 声明本页为基于实际使用的独立撰写，非官方文档，产品行为与定价随时间变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Windows 代理记录应用与模型 API 间的全部请求
- trace 视图读取完整提示词、响应与 token 计数
- 自定义属性隔离环境/租户流量，按属性设速率限制
- 过滤后的请求日志可导出 CSV 用于成本复盘

## 适用场景

- 监控支持助手等生产 LLM 应用的流量与异常请求
- 让模型支出可见，按属性做成本告警与限额
- 调试客户投诉时按租户过滤并回看完整 trace

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  Helicone - LLM observability, prompt tracing, request logging, API traffic monitoring
> L19: A backend engineer at a twelve person SaaS company, running Helicone as a local Windows proxy for their support ass
> L59: Helicone is a trademark of its respective owner. This page is an independent write up based on hands on use. Produc

## 星数曲线

```mermaid
xychart-beta
    title "komarov-brian52/helicone 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 13 --> 474
    line [51, 188, 254, 371, 436, 436]
```

2026-12-24 51 → 2026-12-29 436（+385）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `8023752affc3` · [字段定义](../../DATASET.md)*
