# ProprietaryLegal/volta-v100-research

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ProprietaryLegal/volta-v100-research) · [官网](https://proprietarylegal.github.io/volta-v100-research/) · 个人维护

**在 Tesla V100 上运行大型模型的研究文档集**

PLI Labs 关于在 2018 年 Tesla V100（Volta, sm_70）上运行大型模型的长期研究文档库，只存文档不存引擎代码：index.md 长文讲解 Volta 架构与逐项优化（含失败项），builds.md 汇总 4 个构建及其指标，另含四卡 SXM2 NVLink 硬件清单与采购链接、sm_70 内核构建方法、可复用的测试方法文档与来源研究。所有数字标注 MEASURED/UPSTREAM/ESTIMATE，附链接检查脚本与 GitHub Pages 站点构建方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个 V100 构建（sPLIt/uPLIft/AmPLIfy 等）及全部采用与落选优化表
- 四卡 SXM2 NVLink 硬件清单：部件链接、价格、组装与散热
- sm_70 自定义内核构建方法与可复用测试方法文档
- 数字分级标注 MEASURED/UPSTREAM/ESTIMATE，失败如实记录

## 适用场景

- 手头有 V100 想跑大模型，查哪些优化适用
- 按硬件清单采购搭建四卡 NVLink 板
- 参考其测试方法设计自己的推理基准

## 场景标签

 · 领域:AI 硬件/推理研究

## 证据(README 行号)

> L8: This repository is the single home of PLI Labs' research on the Tesla V100 (Volta, sm_70). It holds documents, not
> L17: |index.md|The post: Volta's architecture, how it compares with newer chips, how it was made to work under 1Cat-vLLM

## 星数曲线

```mermaid
xychart-beta
    title "ProprietaryLegal/volta-v100-research 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `72a5a4631f59` · [字段定义](../../DATASET.md)*
