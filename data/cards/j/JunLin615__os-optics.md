# JunLin615/os-optics

⭐ 93 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/JunLin615/os-optics) · [官网](https://opensci-optics.com/) · 个人维护 · 中文 README

**本地光学设计与仿真 Python 引擎，可由编码 agent 驱动**

MIT 许可、本地运行的 Python 光学设计与物理仿真引擎：支持多元件成像镜头、折反望远镜与自由空间量子光路的设计，提供 3D 光线追迹、高斯光束传播、偏振与干涉分析、PSF/MTF、鬼像与腔体计算，内置 3,000+ 真实元件离线目录，并通过 JSON 数据契约与衍射、量子光子学、优化库互操作。核心无状态、纯 Python（依赖 numpy/scipy/pydantic/shapely），提供 CLI、Python API 与 3D 查看器，支持多进程并行与编码 agent 工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无状态仿真核心支持多进程并行与 agent swarm 探索
- 3,000+ 真实元件版本化离线目录与自定义自由曲面建模
- 内置 interop 数据契约，交接 LightPipes/Perceval/QuTiP/SciPy 等库
- 结构化 JSON CLI、自描述 schema 与确定性退出码

## 适用场景

- 设计并验证多元件成像镜头的公差与 MTF
- 搭建自由空间量子光学实验台的 3D 布局与容差分析
- 在 Python 科学计算栈中做光学仿真与参数寻优
- 让编码 agent 通过 CLI 自动化光学设计流程

## 场景标签

 · 领域:科研工程仿真/光学设计

## 证据(README 行号)

> L27: **OS Optics** (`os-optics`) is a deterministic, local-first Python optical design and physical simulation engine re
> L51: - **Ultra-light pure Python core** — Installs in seconds on Windows, macOS, and Linux (Python 3.11+) with only `num
> L5:  Open-source Python optical design &amp; simulation engine — built for engineers, parallel optimization, and AI codi

## 星数曲线

```mermaid
xychart-beta
    title "JunLin615/os-optics 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 42 --> 97
    line [46, 49, 51, 53, 57, 62, 64, 67, 69, 72, 74, 77, 79, 84, 85, 90, 93, 93]
```

2026-12-02 46 → 2026-12-26 93（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f36f33404acc` · [字段定义](../../DATASET.md)*
