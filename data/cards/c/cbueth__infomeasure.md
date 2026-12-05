# cbueth/infomeasure

⭐ 82 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/cbueth/infomeasure) · [官网](https://infomeasure.org/) · 组织维护

**面向研究者计算熵、互信息、传递熵等信息度量的 Python 包**

提供离散与连续变量的信息度量计算库，覆盖熵、互信息、传递熵等，支持多种估计技术。核心度量已用 Rust 重写为 infomeasure-rs，提供编译期类型安全与 GPU 加速，面向生产或大规模分析场景。通过 PyPI pip 与 conda-forge 安装，文档站点 infomeasure.org 提供 Guide，README 列出多篇引用该包的研究论文（隐私、风电监测、脑网络等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持离散与连续变量的熵、互信息、传递熵等信息度量及多种估计技术
- 核心度量提供 Rust 实现（infomeasure-rs），含 GPU 加速
- 可通过 PyPI pip 或 conda-forge 渠道安装
- 被隐私、风电、神经科学等领域研究论文引用

## 适用场景

- 科研中计算时间序列间的传递熵或互信息
- 复杂网络与信息论分析中估计离散/连续熵
- 大规模生产分析场景下使用 Rust 实现加速计算

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L31: Continuous and discrete entropy and information measures using different estimation
> L66: pip install infomeasure

## 星数曲线

```mermaid
xychart-beta
    title "cbueth/infomeasure 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-25", "2026-12-02", "2026-12-05"]
    y-axis "stars" 78 --> 83
    line [80, 79, 80, 81, 82, 82]
```

2026-11-02 80 → 2026-12-05 82（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e09bd1197e30` · [字段定义](../../DATASET.md)*
