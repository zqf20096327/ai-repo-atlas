# AnotiaWang/awesome-decision-models

⭐ 796 · Python · CC0-1.0 · 推送 2026-12-21 · [GitHub](https://github.com/AnotiaWang/awesome-decision-models) · [官网](https://anotiawang.github.io/awesome-decision-models/) · 个人维护

**决策模型（System One / typed decision models）资源策展清单**

社区维护的决策模型清单，收录托管 API、开放权重模型、运行时、SDK、应用、基准与论文。决策模型读取文本/JSON/图像等状态与预定义问题，返回选项概率而非自由文本，问题类型包括 Noul（是/否）、Choice（单选）和 Score（评分），部分模型返回框或文本片段等结构化结果。条目按托管 API 与开放权重模型分类，开放权重条目标注各自基准得分且注明不可跨条目比较，并欢迎社区 PR 补充。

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

- 收录托管 API 与开放权重两类决策模型条目
- 统一围绕 /v1/systemone 兼容请求格式组织条目
- 开放权重条目标明许可证（如 Apache-2.0、CC BY-NC 4.0）与权重获取方式
- 提供英文与简体中文双语 README

## 适用场景

- 为应用选型决策模型时浏览可用 API 与开源模型
- 查找可自托管且返回结构化概率的模型实现
- 了解决策模型领域的基准、论文与研究进展

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: A curated list of decision models (also called System One models or typed decision models) and the APIs, runtimes, t
> L9: Community-maintained and not affiliated with any model provider. Pull requests welcome.

## 星数曲线

```mermaid
xychart-beta
    title "AnotiaWang/awesome-decision-models 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 718 --> 803
    line [725, 728, 729, 731, 740, 750, 758, 761, 763, 764, 765, 766, 767, 774, 775, 776, 778, 782, 784, 787, 790, 791, 792, 794, 795, 796]
```

2026-11-24 725 → 2026-12-23 796（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `701a3e8c256b` · [字段定义](../../DATASET.md)*
