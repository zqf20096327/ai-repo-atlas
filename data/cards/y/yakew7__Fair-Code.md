# yakew7/Fair-Code

⭐ 75 · HTML · MIT · 推送 2026-11-29 · [GitHub](https://github.com/yakew7/Fair-Code) · [官网](https://www.thefaircode.xyz) · 个人维护

**面向研究者与公众的算法偏见审计集合：测量并修复公平性差距**

一个持续进行的研究与工程项目，包含 7 个开源偏见审计，覆盖刑事司法、招聘、信贷、医疗、福利和租户筛选领域。每个审计遵循统一流程：训练含偏模型→测量公平性差距→移除受保护属性及其代理变量→重新测量。每个审计同时提供 unfair.py/fair.py 两个 Python 脚本和完整 Jupyter notebook，附代理变量检测与注释说明；另有系列医疗 AI 偏见解释文章。数据集采用 ProPublica COMPAS、UCI German Credit、UCI Adult 等公开数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个领域审计，每个提供不公平/公平双版本脚本与 notebook
- 统一流程：训练偏置模型→测量差距→移除代理变量→复测
- 附系列医疗 AI 偏见解释文章（校准、缺失数据、种族校正等）
- 使用 COMPAS、UCI German Credit、UCI Adult 等公开数据集

## 适用场景

- 复现各领域的公平性差距测量与缓解流程
- 学习代理变量如何在删除受保护属性后泄漏信号
- 为医疗 AI 负责任部署讨论收集审计案例与解释材料

## 场景标签

`教程课程` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L27: Fair Code is an ongoing research and engineering project that exposes bias in real-world AI systems and demonstrate
> L29: Every audit follows the same pipeline:
> L37: Each audit ships as both a pair of Python scripts (`unfair.py` / `fair.py`) for direct execution and a Jupyter note

## 星数曲线

```mermaid
xychart-beta
    title "yakew7/Fair-Code 星数(近 9 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-12-02"]
    y-axis "stars" 52 --> 77
    line [54, 55, 54, 71, 72, 73, 74, 75, 75]
```

2026-10-30 54 → 2026-12-02 75（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `75d8c3925693` · [字段定义](../../DATASET.md)*
