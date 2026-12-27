# jjiantong/Awesome-KV-Cache-Optimization

⭐ 435 · Python · 推送 2026-12-26 · [GitHub](https://github.com/jjiantong/Awesome-KV-Cache-Optimization) · [官网](https://jjiantong.github.io/Awesome-KV-Cache-Optimization/) · 组织维护 · 中文 README

**LLM 服务中 KV Cache 优化方法的论文策展清单**

配套 ACL 2026 Findings 综述论文的论文聚合仓库，持续收录无需重训练或架构修改、面向服务时系统指标的 KV Cache 优化方法。按自建的系统行为分类法组织文献：Temporal（何时访问/计算 KV）、Spatial（KV 放置与迁移）、Structural（KV 表示与管理）三大维度，并分析跨行为协同设计与行为-目标效应。含 Tools/Simulators/Benchmarking 资源区、交互式论文浏览器网站，README 内为论文表格（标题/类型/代码链接）。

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

- 按 Temporal/Spatial/Structural 系统行为分类法组织论文
- 持续更新：收录条目附论文链接与开源代码链接
- 提供交互式论文浏览网站与基准/仿真工具资源区
- 含跨行为协同设计与行为-目标效应分析章节

## 适用场景

- 查找 KV Cache 调度/压缩/放置方向的论文与开源实现
- 综述 LLM 推理服务优化的研究分类与开放问题
- 为服务系统设计寻找可参考的调度或缓存管理方法

## 场景标签

`科研工具` `精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: This repository accompanies our survey paper (**ACL 2026 Findings**):
> L15: This repository maintains a continuously updated collection of **system-aware, serving-time, KV-centric** optimizat
> L20: 📚 The taxonomy serves as a stable organizing framework, while the paper collection below is continuously updated as

## 星数曲线

```mermaid
xychart-beta
    title "jjiantong/Awesome-KV-Cache-Optimization 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-05", "2026-12-16", "2026-12-17", "2026-12-26", "2026-12-27"]
    y-axis "stars" 427 --> 436
    line [428, 429, 432, 433, 434, 435, 435]
```

2026-11-28 428 → 2026-12-27 435（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3843a1073725` · [字段定义](../../DATASET.md)*
