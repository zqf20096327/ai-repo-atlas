# abubakarsiddik31/zdr

⭐ 38 · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/abubakarsiddik31/zdr) · [官网](https://abubakar-siddik.com/guides/zero-data-retention-llm-providers) · 个人维护

**面向开发者的 LLM 供应商零数据保留政策参考清单**

汇总 16 家 LLM 供应商的零数据保留（ZDR）政策：每个供应商一页，记录默认保留行为、开启方式（默认/自助/申请/不可用）、例外情形与文档来源链接。覆盖前沿云服务商、开源模型推理商与网关，并附选择路径的流程图、威胁模型、合规（HIPAA/SOC 2/GDPR）与自托管等主题指南。所有声明链接到供应商官方文档，2026 年政策变动有专章记录。Web 版形式提供，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 家供应商的 ZDR 可用性与默认保留期逐项对照
- 每条声明链接供应商官方文档并标注来源
- 含自选路径流程图与 HIPAA/GDPR 合规主题指南
- 专章记录 2026 年各供应商政策变化

## 适用场景

- 选型时核对哪些 LLM API 支持零数据保留
- 处理敏感数据的合规评估中引用供应商文档
- 决定自托管还是使用云 API 时参考路径对比

## 场景标签

 · 领域:AI 治理/合规知识

## 证据(README 行号)

> L5: **Which LLM providers offer zero data retention, how to turn it on, and what it still doesn't cover.**
> L21: One page per provider: defaults, how to turn ZDR on, exceptions, how to check it, and numbered sources.

## 星数曲线

```mermaid
xychart-beta
    title "abubakarsiddik31/zdr 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 30 --> 39
    line [31, 32, 33, 34, 35, 36, 37, 38, 38]
```

2026-12-01 31 → 2026-12-30 38（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a500c2b5c3c3` · [字段定义](../../DATASET.md)*
