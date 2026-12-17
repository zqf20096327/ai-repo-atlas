# AI-Hypercomputer/tpu-codesign

⭐ 124 · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/AI-Hypercomputer/tpu-codesign) · [官网](https://ai-hypercomputer.github.io/tpu-codesign/) · 组织维护

**面向 TPU 用户的模型架构设计与优化指南文档**

Google 维护的在线指南，提供面向 Google Cloud TPU（Ironwood/TPU v7x 等）训练与服务 LLM/MoE 的硬件相关设计原则：13 条 shape 规则与架构原则、MoE 协同设计模式、低精度数值规则、并行策略与系统映射，含约 100B LatentMoE 参考配置与 XProf 诊断清单。文档以 MkDocs 站点、单页 Markdown 和章节形式分发，属知识性资料而非可运行软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 条硬件相关设计原则，覆盖 shape 规则、架构选择与并行映射
- MoE 协同设计模式与 FP8 等低精度数值规则
- 提供约 100B Ironwood LatentMoE 参考配置与 6-signal XProf 诊断清单
- 包含 Trillium (TPU v6e) 与 Ironwood 对照说明

## 适用场景

- 在 TPU 上设计或调整 LLM/MoE 架构时查阅硬件适配原则
- 为 TPU 训练与服务选择并行策略与低精度方案
- 按诊断清单排查 TPU 上的性能问题

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: Google designed TPUs from the ground up for machine learning efficiency and performance per total cost of ownership 
> L10: ## Chapters
> L26: The book and blog are built from the Markdown files in `docs/` using Material for MkDocs:

## 星数曲线

```mermaid
xychart-beta
    title "AI-Hypercomputer/tpu-codesign 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 8 --> 134
    line [18, 72, 88, 91, 93, 97, 101, 102, 104, 105, 106, 112, 115, 116, 119, 121, 123, 124, 124]
```

2026-11-18 18 → 2026-12-17 124（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `6cfb18ad9eb1` · [字段定义](../../DATASET.md)*
