# jjiantong/Awesome-KV-Cache-Optimization

⭐ 432 · Python · 推送 2026-12-05 · [GitHub](https://github.com/jjiantong/Awesome-KV-Cache-Optimization) · [官网](https://jjiantong.github.io/Awesome-KV-Cache-Optimization/) · 组织维护 · 中文 README

**面向系统研究者的 KV Cache 优化论文分类清单（ACL 2026 Survey 伴随仓库）**

墨尔本大学团队的 ACL 2026 Findings 综述伴随仓库，持续收录无需重训练或架构修改、作用于服务时系统指标的 KV Cache 优化方法。以自提出的三维分类法组织文献：Temporal（何时访问/计算 KV）、Spatial（KV 放置与迁移）、Structural（KV 表示与管理），每条论文附类型描述与代码链接，并设 Tools, Simulators & Benchmarking 资源区与在线交互式论文浏览网站。收录会随 News 更新滚动补充新论文，并分析跨行为的协同设计关联与开放挑战。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Temporal/Spatial/Structural 三维分类法组织 KV Cache 优化文献
- 持续更新论文列表（News 显示分批新增数十篇）
- 条目附类型说明、代码链接与 star 标注
- 配套网站提供交互式论文浏览器

## 适用场景

- 为 LLM 推理服务系统的研究找相关工作
- 按分类维度快速定位调度/流水线/压缩类方法
- 跟进 KV Cache 优化方向的最新论文

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: This repository accompanies our survey paper (**ACL 2026 Findings**):
> L15: This repository maintains a continuously updated collection of **system-aware, serving-time, KV-centric** optimizat
> L20: 📚 The taxonomy serves as a stable organizing framework, while the paper collection below is continuously updated as

## 星数曲线

```mermaid
xychart-beta
    title "jjiantong/Awesome-KV-Cache-Optimization 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 422 --> 433
    line [423, 425, 427, 426, 427, 428, 429, 432, 432]
```

2026-11-06 423 → 2026-12-06 432（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2b4402f304bb` · [字段定义](../../DATASET.md)*
