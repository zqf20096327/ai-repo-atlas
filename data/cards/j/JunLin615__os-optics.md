# JunLin615/os-optics

⭐ 53 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/JunLin615/os-optics) · [官网](https://opensci-optics.com/) · 个人维护 · 中文 README

**面向工程师与 AI 编码代理的本地光学设计仿真 Python 引擎**

以 MIT 许可发布的本地优先 Python 光学设计与物理仿真引擎：支持多组元成像透镜、折反射望远镜与百件级自由空间量子光台设计，提供 3D 光线追迹、高斯光束传播、偏振/干涉/PSF/MTF/鬼像/腔分析。引擎无状态、无 I/O、无许可锁，输出规范 JSON 与 SHA-256 哈希以便并行与多代理工作流复现；内置 3,000+ 实体元件离线目录，通过 interop 契约对接 SciPy/Optuna、Perceval/QuTiP 等科学库。Python 3.11+ 即装即用，无编译、无 GPU 要求。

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

- 无状态并行仿真核心，支持多进程与 agent swarm 并发探索
- 每个数值输出 value_basis 标注模型值/边界/估计，超范围标记 INDETERMINATE
- 3,000+ 实体光学元件的版本化离线目录与自定义处方
- JSON CLI 自描述 schema，确定性退出码与 SHA-256 结果哈希

## 适用场景

- 设计多组元成像透镜并做公差蒙特卡洛分析
- 搭建自由空间冷原子量子光台并验证光束指向稳定性
- 让编码代理并行探索多组透镜拓扑并客观比较候选
- 与 SciPy/Optuna/Perceval 等库协同做优化或量子光子学计算

## 场景标签

 · 领域:科研工程/光学仿真

## 证据(README 行号)

> L27: **OS Optics** (`os-optics`) is a deterministic, local-first Python optical design and physical simulation engine re
> L44: - **Natively parallel & built for multi-agent swarms** — The simulation core is completely stateless, I/O-free, and

## 星数曲线

```mermaid
xychart-beta
    title "JunLin615/os-optics 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 45 --> 54
    line [46, 49, 51, 53, 53]
```

2026-12-02 46 → 2026-12-07 53（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `f6b5e192310f` · [字段定义](../../DATASET.md)*
