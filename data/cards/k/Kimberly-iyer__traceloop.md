# Kimberly-iyer/traceloop

⭐ 436 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Kimberly-iyer/traceloop) · [官网](https://kimberly-iyer.github.io/traceloop/) · 个人维护

**面向 LLM 应用开发者的提示词/令牌/延迟追踪与 agent 调试工具**

Traceloop 是面向 LLM 应用开发者的可观测性工具，追踪跨模型调用的提示词、token 数与延迟，用于排查生产环境中的 agent 行为。README 以 Windows 10/11 参考页形式呈现：描述一名后端工程师的日常使用流程，包括实时 trace 流过滤失败的工具调用、按环境（staging/production）拆分项目、SDK 一行代码接入、并排对比异常与健康 trace、导出筛选后的 trace 集交给 QA、以及 token 消耗看板。需注意本页面为独立撰写，与 Traceloop 团队无关联。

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

- 实时 trace 流：一次点击查看提示词、模型响应与 token 数
- SDK 接入为一行改动，首次 trace 约一分钟内出现
- 按环境标签拆分项目，支持保存视图与导出 trace 集
- token 消耗看板支持按周对比与标记异常提示词

## 适用场景

- 排查生产环境中 agent 的失败工具调用与异常 trace
- 发布前核对 token 消耗并定位引发峰值的提示词
- 将筛选后的 trace 集导出交给 QA 复核

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L31: A new agent gets its own project and an environment tag before the first prompt ever ships. The engineer keeps stag
> L59: Traceloop is a trademark of its respective owner. This page is an independent write-up for Windows users and is not

## 星数曲线

```mermaid
xychart-beta
    title "Kimberly-iyer/traceloop 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 12 --> 474
    line [50, 178, 258, 372, 436, 436]
```

2026-12-24 50 → 2026-12-29 436（+386）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `77704b0bcb85` · [字段定义](../../DATASET.md)*
