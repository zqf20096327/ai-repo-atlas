# JunLin615/os-optics

⭐ 112 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/JunLin615/os-optics) · [官网](https://opensci-optics.com/) · 个人维护 · 中文 README

**面向工程师与 AI 编码 agent 的本地光学设计与仿真 Python 引擎**

MIT 许可、本地运行的 Python 光学设计与物理仿真引擎：支持多片成像镜头、折反式望远镜与百件级自由空间光平台设计，提供 3D 光线追迹、高斯光束传播、偏振/干涉/PSF/MTF/鬼像/谐振腔分析，内置 3,000+ 真实元件目录与离线搜索。核心无状态、纯 Python，输出结构化 JSON 与确定性哈希，可从 Python API、CLI 或编码 agent（DeepSeek Harness、Claude Code、Codex、Cursor 等）驱动，Python 3.11+ 仅依赖 numpy/scipy/pydantic/shapely。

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

- 无状态仿真核心支持并行 worker 与多 agent 并发探索，结果以 canonical JSON + SHA-256 哈希保证可复现
- 内置 3,000+ 真实光学元件离线目录与自定义处方（非球面/自由曲面/晶体/CSV）
- inter-op 数据契约对接 LightPipes/prysm/POPPY、Perceval/QuTiP、SciPy/Optuna 等科学库
- 每个数值标注 value_basis（MODEL/LOWER_BOUND/UPPER_BOUND/ESTIMATE）声明模型适用范围

## 适用场景

- 设计并验证成像镜头处方并做 Monte Carlo 公差分析
- 搭建并仿真 Rb-87 冷原子自由空间量子光学平台
- 让编码 agent 通过 JSON CLI 自动化光学设计迭代
- 与 Python 衍射、量子光子学、优化库协同工作流

## 场景标签

 · 领域:科研工程仿真/光学设计

## 证据(README 行号)

> L28: **OS Optics** (`os-optics`) is a deterministic, local-first Python optical design and physical simulation engine re
> L60: - **Ultra-light pure Python core** — Installs in seconds on Windows, macOS, and Linux (Python 3.11+) with only `num

## 星数曲线

```mermaid
xychart-beta
    title "JunLin615/os-optics 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 43 --> 116
    line [49, 51, 53, 57, 62, 64, 67, 69, 72, 74, 77, 79, 84, 85, 90, 93, 95, 106, 110, 110]
```

2026-12-03 49 → 2027-01-02 110（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `fec9588a8b44` · [字段定义](../../DATASET.md)*
