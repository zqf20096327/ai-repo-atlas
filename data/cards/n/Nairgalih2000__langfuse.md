# Nairgalih2000/langfuse

⭐ 437 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Nairgalih2000/langfuse) · [官网](https://nairgalih2000.github.io/langfuse/) · 个人维护

**面向工程团队的 LLM 可观测性平台：追踪提示词与评估模型输出**

该仓库是一份关于 Langfuse 的独立参考页面，面向在 Windows 10/11 上使用 Langfuse 的平台工程师。内容以问答形式描述日常工作流：在 Traces 视图中查看生产流量的提示、检索上下文、模型响应与延迟；通过 span 展开对比提示模板；用 Scores、保存的过滤器与数据集项闭环问题并分享带过滤条件的 trace URL。README 明确声明该页面为独立撰写，与 Langfuse 项目无隶属关系，项目本体由 Langfuse 团队维护。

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

- 提供 trace 调试视图：提示、检索上下文、模型响应与延迟逐 span 展开
- 支持 prompt 版本管理与对保存数据集的回放测试
- 通过 session/user ID 标注 trace 元数据以支撑检索
- 提供自托管与云部署形态

## 适用场景

- 排查助手在某些时段回答错误的原因
- 把调试结论以带过滤器的 trace URL 分享给同事
- 对 prompt 修改先在保存数据集上验证再上线

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20: A platform engineer at a twelve person AI startup, running a support assistant that answers customer tickets. They 
> L60: Langfuse is developed and maintained by the Langfuse team. This page is an independent write up and is not affiliat

## 星数曲线

```mermaid
xychart-beta
    title "Nairgalih2000/langfuse 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 476
    line [42, 186, 259, 372, 437, 437]
```

2026-12-24 42 → 2026-12-29 437（+395）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d306089726ca` · [字段定义](../../DATASET.md)*
