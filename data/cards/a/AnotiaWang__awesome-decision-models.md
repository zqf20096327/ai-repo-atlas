# AnotiaWang/awesome-decision-models

⭐ 801 · Python · CC0-1.0 · 推送 2026-12-24 · [GitHub](https://github.com/AnotiaWang/awesome-decision-models) · [官网](https://anotiawang.github.io/awesome-decision-models/) · 个人维护

**决策模型（System One）资源清单：API、开源模型、运行时与论文**

社区维护的决策模型策展清单，收录托管 API、开源权重模型、运行时、SDK、应用、基准与研究。清单围绕 System One 模型概念组织：模型读取状态（文本/JSON/媒体）与预定义问题，返回各选项概率而不生成自由文本，问题类型包括 Noul（是/否）、Choice、Score 等，部分还返回边界框或源文本区间。分托管 API 与开源模型两类条目，注明多数模型接受相同的请求格式；声明不隶属于任何模型提供商，接受 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按托管 API 与开源模型两类组织决策模型条目
- 给出 System One 模型的定义与请求格式（Noul/Choice/Score 等）
- 收录多个开源权重决策模型及其基准分数与许可证信息
- 提供英文与简体中文双语版本及网站

## 适用场景

- 为需要结构化判定输出的应用挑选决策模型
- 了解哪些托管 API 兼容同一请求格式
- 查找可本地部署的开源决策模型与权重

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: A curated list of decision models (also called System One models or typed decision models) and the APIs, runtimes, t
> L7: A decision model reads a state (such as text, JSON, or media) and questions with answers you define up front. It ret
> L9: Community-maintained and not affiliated with any model provider. Pull requests welcome.

## 星数曲线

```mermaid
xychart-beta
    title "AnotiaWang/awesome-decision-models 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 722 --> 808
    line [729, 731, 740, 750, 758, 761, 763, 764, 765, 766, 767, 774, 775, 776, 778, 782, 784, 787, 790, 791, 792, 794, 795, 796, 797, 800, 801]
```

2026-11-27 729 → 2026-12-26 801（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `fc1bc74772f5` · [字段定义](../../DATASET.md)*
