# sou350121/Spatial-Intelligence-Handbook

⭐ 43 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/sou350121/Spatial-Intelligence-Handbook) · [官网](https://kensou.mintlify.app) · 个人维护 · 中文 README

**跨机器人形态的空间智能（SLAM/3D重建）论文手册**

一本以仓库形式维护的跨 embodiment 空间智能阅读手册与论文地图：按 foundations（3DGS/VGGT/Depth Foundation/空间数学等共用原语）、crossing（同一问题在机械臂/无人机/自驾/水下间的横向对比）、embodiments（按平台组织）三层组织内容，配套 Atlas 论文地图（五轴分类、JSONL 记录、3,665 条坐标条目）与每周进展/每日收录报告，提供六类读者分流入口与本地检索方式。内容以 CC BY 4.0 发布，接受 Issue/PR 贡献，并与 VLA-Handbook、Physics-Gen-Handbook 组成感知/动作/生成三册。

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

- Atlas 按 problem/representation/sensor/paradigm/time 五轴组织论文记录，以 JSONL 为坐标源（3,665 条）
- crossing 对比需满足跨 ≥3 embodiment、附论文来源、至少 1 个工程数字、文末 Boundary 段
- foundations 收录 13 zones / 228 篇共用方法，sensor-physics 为 SWaP-C 独家轴
- 与 VLA-Handbook（action）、Physics-Gen-Handbook（generation）构成三册分工

## 适用场景

- 跨 embodiment 转岗的算法工程师按分流入口建立 SLAM/VIO 框架
- 研究者用 failure-modes-atlas 对比图寻找论文选题
- 传感器/硬件团队查阅 SWaP-C 工程对比
- 按标题、模型名或 arXiv 编号检索某篇论文的收录记录

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L69:  <code>foundations/</code> · 多个平台共用的基础方法 · <code>13 zones · 228 篇</code>
> L83: 把各 embodiment 的同类问题按适用条件横向对比。写入门槛极高:必须跨 ≥3 embodiment、每 embodiment 附论文来源、至少 1 个工程数字、文末必须有 Boundary 段。
> L130: **A cross-embodiment spatial-AI handbook.**

## 星数曲线

```mermaid
xychart-beta
    title "sou350121/Spatial-Intelligence-Handbook 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-19", "2026-12-24", "2026-12-29"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-30 40 → 2026-12-29 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b321c1bb7ebe` · [字段定义](../../DATASET.md)*
