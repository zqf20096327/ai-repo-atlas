# lambdamikel/GenEd

⭐ 22 · Common Lisp · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/lambdamikel/GenEd) · [官网](https://www.michael-wessel.info/thesis.html#gened) · 个人维护

**为可视化记法做形式化语义推理的 Common Lisp 编辑器**

1996 年汉堡大学认知系统实验室的学士论文产物，用 Common Lisp 与 CLIM 编写：以图形编辑器形式定义 Petri 网、状态机、ER 图等视觉形式法的语法与语义，借助 CLASSIC 描述逻辑系统的 ABox 实例分类服务对图形对象组合进行分类，拓扑空间关系是定义的核心。本发布版已禁用 CLASSIC 分类功能（源码不可得），作者提及可改接 Racer 推理器。运行需 LispWorks 6.1 与 Ubuntu 32bit Motif 的 CLIM，另有 2026 年 Symbolics Lisp Machine 移植版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过加载 CLASSIC 知识库定义视觉形式法（Petri 网、状态机、ER 图）
- 基于描述逻辑 ABox 实例分类对图形对象组合进行分类
- 拓扑空间关系作为图形元素的形式化定义手段
- 支持 LispWorks CLIM 与 Symbolics Genera 两种运行环境

## 适用场景

- 研究与复现描述逻辑驱动的图形语法分类方法
- 以形式化方式编辑和检验 Petri 网等视觉记法
- Common Lisp/CLIM 历史软件的运行与移植参考

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L20: A key innovative feature was its capability to classify constellations
> L22: ABox instance classification service of the CLASSIC Description Logic
> L38: point. So, the classification capabilities of Gened are not available

## 星数曲线

```mermaid
xychart-beta
    title "lambdamikel/GenEd 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-25 22 → 2026-12-24 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `6cf5cdd1873e` · [字段定义](../../DATASET.md)*
