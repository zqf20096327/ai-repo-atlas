# InternLM/VSR

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/InternLM/VSR) · 组织维护

**ICLR 2026 论文官方仓库：像素引导的图表解析方法**

论文 Visual Self-Refine 的官方实现仓库。方法将图表解析组织为像素引导的反馈循环：先预测锚点，渲染为图表，检查渲染结果，再基于像素验证修正最终解析输出。仓库提供依赖安装、图表生成、数据管线（锚点缩放映射与渲染）及基于 API 的基准评测脚本，附 arXiv 链接与 BibTeX 引用条目。主要面向复现论文实验的研究者。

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

- 像素引导的反馈式图表解析流程（预测→渲染→检查→修正）
- 提供图表生成与数据管线脚本
- 提供基于 API 的基准评测脚本（eval_api.py）
- 附 arXiv 链接与 BibTeX 引用条目

## 适用场景

- 复现论文的图表解析实验
- 将像素验证式解析流程应用于图表数据集评测
- 生成论文相关的图表数据

## 场景标签

`模型评测` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L3:  Visual Self-Refine: A Pixel-Guided Paradigm for Accurate Chart Parsing
> L16:  Visual Self-Refine (VSR) turns chart parsing into a pixel-guided feedback loop: predict anchors, render them, insp

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/VSR 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-27 36 → 2026-12-26 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `581da16d27db` · [字段定义](../../DATASET.md)*
