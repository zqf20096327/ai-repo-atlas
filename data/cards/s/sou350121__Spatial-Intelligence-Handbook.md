# sou350121/Spatial-Intelligence-Handbook

⭐ 43 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/sou350121/Spatial-Intelligence-Handbook) · [官网](https://kensou.mintlify.app) · 个人维护 · 中文 README

**跨机器人平台的空间智能论文手册：横向比较 SLAM/3D 表征与部署取舍**

一份按手册结构组织的空间智能（spatial AI）论文聚合与解读仓库，将 SLAM/VIO、3DGS、VGGT、depth foundation、传感器物理等基础方法收录在 foundations/ 目录，并在 crossing/ 目录把同一问题在机械臂、无人机、自驾、人形、水下等不同 embodiment 上横向对比。附带按五轴分类的论文地图 Atlas（3,665 条 JSONL 记录）、每日/每周进展报告与部署坑清单。面向跨平台转岗的算法工程师、找研究课题的科研者与传感器硬件团队，内容以 CC BY 4.0 发布，无代码运行环节。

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

- foundations/ 收录 13 个分区、221 篇平台共用基础方法文章
- Atlas 论文地图按 problem/representation/sensor/paradigm/time 五轴组织 3,665 条记录
- crossing/ 目录要求跨 ≥3 embodiment、附论文来源、至少 1 个工程数字的写入门槛
- 与 VLA-Handbook、Physics-Gen-Handbook 构成感知/动作/生成三册体系

## 适用场景

- 跨平台转岗时快速建立 SLAM/VIO 与 3D 表征的跨 embodiment 框架
- 查找下一个研究 idea 的跨平台失败模式对比
- 传感器/硬件团队对照 SWaP-C 工程约束做选型
- 用 Atlas 按周追踪空间智能领域的论文收录

## 场景标签

`科研工具` `精选清单` · 领域:学习与行业

## 证据(README 行号)

> L69:  <code>foundations/</code> · 多个平台共用的基础方法 · <code>13 zones · 221 篇</code>
> L128: 对方的论文。**这本 handbook 聚焦同一类空间问题在不同 embodiment 下的表示、传感器与部署取舍。**

## 星数曲线

```mermaid
xychart-beta
    title "sou350121/Spatial-Intelligence-Handbook 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-26 40 → 2026-12-25 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f00e0ad7a86d` · [字段定义](../../DATASET.md)*
