# general-molecular-simulations/so3lr

⭐ 307 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/general-molecular-simulations/so3lr) · [官网](https://arxiv.org/abs/2611.06237) · 组织维护

**覆盖全元素的预训练机器学习力场，用于反应性分子动力学模拟**

SO3LR Tauri 是一个预训练机器学习力场，结合 SO3krates 神经网络与通用成对力场，覆盖 H 到 At（Z=1–85），用于反应性（生物）分子模拟。提供命令行界面做几何优化、分子动力学与评估，也可作为 ASE calculator 在 Python 中使用；支持 CUDA/ROCm GPU 与 CPU-only 机器（内置 C++/OpenMP CPU 引擎）。安装用 uv/git clone，也提供 Colab notebook 与轻量网页版免本地安装。模型随包捆绑，训练/测试数据集发布于 Zenodo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 H 到 At（Z=1–85）全元素范围的预训练机器学习力场
- CLI 支持几何优化、分子动力学与评估，并提供 ASE calculator 接口
- CPU-only 机器可用 C++/OpenMP 引擎（GCC 11+），首次使用时编译内核
- 多个模型规格可选（tauri-m/l/s 及 legacy so3lr），可加载微调模型

## 适用场景

- 生物分子的反应性分子动力学模拟
- 分子几何优化与能量/力评估
- 通过 ASE calculator 嵌入 Python 模拟流程
- 周期表全域元素的量子化学级模拟研究

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: SO3LR - pronounced *Solar* - is a pretrained machine-learned force field for
> L49: SO3LR provides a command-line interface for geometry optimization, molecular

## 星数曲线

```mermaid
xychart-beta
    title "general-molecular-simulations/so3lr 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 284 --> 309
    line [286, 293, 294, 293, 294, 295, 297, 298, 299, 300, 301, 302, 303, 304, 307, 307]
```

2026-11-08 286 → 2026-12-08 307（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `40b946503924` · [字段定义](../../DATASET.md)*
