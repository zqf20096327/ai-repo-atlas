# OmniJev/awesome-jev-gallery

⭐ 453 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/OmniJev/awesome-jev-gallery) · [官网](https://omnijev.github.io/awesome-jev-gallery/) · 个人维护

**System One/Jev 决策模型的论文、开源模型与评测清单**

围绕 TypeSafe 的 System One 模型与 Jev 接口的聚合清单：收录启动公告与技术文章、开放权重模型（0.3B 至 31B 多模态/多语言决策模型）、Jev 兼容推理引擎与运行时、基准与排行榜（JevBench）、独立复现与评论文章。条目按论文/开源/基准/带代码分类组织，各条目给出模型规模、输出形态（每选项校准概率）、性能数字与代码/模型链接。面向想了解或复现 Jev 形态决策模型的开发者与研究者，2026-09 新增基准板块与纯论文子清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 40+ 开源 Jev 兼容决策模型与 LoRA 适配器
- 覆盖浏览器端（Transformers.js/WebGPU）、CPU、Apple silicon、NVIDIA/AMD GPU 等多种运行环境
- 包含基准 JevBench 与 Leaderboard 板块
- 附带 TypeSafe 官方发布的论文、契约与失败模式文档链接

## 适用场景

- 查找可本地运行的 Jev 兼容决策模型
- 对比各开源决策模型在 JevBench 上的报告结果
- 研究 RLCD 训练与校准概率输出这一模型形态

## 场景标签

`精选清单` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: > Papers, open models and evaluations behind System One models and Jev.
> L40: ## 🧪 Open Source
> L44: - OneJev, Open multimodal System One model in five sizes (0.8B to 31B): typed questions about a screenshot, photo, 

## 星数曲线

```mermaid
xychart-beta
    title "OmniJev/awesome-jev-gallery 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25"]
    y-axis "stars" 449 --> 503
    line [494, 493, 494, 495, 494, 495, 497, 498, 499, 471, 470, 469, 453, 453]
```

2026-11-26 494 → 2026-12-25 453（-41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1dcb11d69a0e` · [字段定义](../../DATASET.md)*
