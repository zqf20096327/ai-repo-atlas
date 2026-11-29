# yakew7/Fair-Code

⭐ 75 · HTML · MIT · 推送 2026-11-28 · [GitHub](https://github.com/yakew7/Fair-Code) · [官网](https://www.thefaircode.xyz) · 个人维护

**面向开发者的算法偏见审计与缓解示例集（7 个领域）**

开源研究工程项目，对刑事司法、招聘、信贷、医疗、福利、租户筛查等领域的模型做偏见审计：每项审计提供 unfair.py/fair.py 两个 Python 脚本与 Jupyter notebook，按「训练带偏模型→测量公平性差距→移除受保护属性及代理变量→复测」的流程执行，并附量化前后对比。基于 scikit-learn 与公开数据集（ProPublica COMPAS、UCI German Credit、UCI Adult 等）。另提供医疗 AI 偏见主题的解说文章清单与网站部署。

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

- 7 项领域审计，各附 unfair.py/fair.py 脚本与逐步 notebook
- 统一流程：测差距→移除受保护属性与代理变量→复测差距
- 量化结果表：如 COMPAS 公平性差距 86.77%→15.69%
- 代理变量检测方法与配套解说文章

## 适用场景

- 复现各领域模型的公平性差距测量流程
- 学习识别并移除携带受保护属性的代理变量
- 参考 notebook 理解偏见审计的完整步骤

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L27: Fair Code is an ongoing research and engineering project that exposes bias in real-world AI systems and demonstrate
> L37: Each audit ships as both a pair of Python scripts (`unfair.py` / `fair.py`) for direct execution and a Jupyter note

## 星数曲线

```mermaid
xychart-beta
    title "yakew7/Fair-Code 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-29"]
    y-axis "stars" 52 --> 77
    line [54, 55, 54, 71, 72, 73, 74, 75, 75]
```

2026-10-27 54 → 2026-11-29 75（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `daefd5e57612` · [字段定义](../../DATASET.md)*
