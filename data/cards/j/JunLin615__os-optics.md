# JunLin615/os-optics

⭐ 57 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/JunLin615/os-optics) · [官网](https://opensci-optics.com/) · 个人维护 · 中文 README

**给光学工程师与 AI agent 的本地 Python 光学设计与仿真引擎**

MIT 许可的本地优先 Python 光学设计与物理仿真引擎：支持多元件成像镜头、折反式望远镜与百元件级自由空间量子光路的三维光线追迹、高斯光束传播、偏振/干涉/PSF/MTF/鬼像/谐振腔分析，内置 3,000+ 真实元件离线目录与自定义面型处方。核心无状态、无 I/O、无许可锁，可并行多进程或 agent 集群探索候选方案；每个输出数值带 value_basis 有效性标注，JSON 结构化结果附 SHA-256 哈希。依赖仅 numpy/scipy/pydantic/shapely，无需编译、GPU、账号或许可服务器。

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

- 无状态引擎支持多进程与多 agent 集群并行探索，JSON 输出 + SHA-256 哈希保证可复现
- 3,000+ 真实元件离线目录，支持非球面/自由曲面等自定义处方与 CSV 导入
- 每个数值带 value_basis 标注（MODEL/LOWER_BOUND/UPPER_BOUND/ESTIMATE/INDETERMINATE）
- 内置 interop 契约对接衍射、量子光子学与优化库（LightPipes/POPPY/Perceval/SciPy 等）

## 适用场景

- 在 Python 中设计并公差分析多元件成像镜头
- 搭建与仿真 Rb-87 冷原子自由空间量子光路
- 让编码 agent（Claude Code/Cursor 等）驱动光学设计与评估循环
- 与 SciPy/Optuna 组合做并行参数扫描与优化

## 场景标签

 · 领域:科研工程仿真/光学设计

## 证据(README 行号)

> L27: **OS Optics** (`os-optics`) is a deterministic, local-first Python optical design and physical simulation engine re
> L44: Most optical tools force a trade-off between closed, seat-locked commercial GUIs and lightweight scripts that lack 

## 星数曲线

```mermaid
xychart-beta
    title "JunLin615/os-optics 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09"]
    y-axis "stars" 45 --> 58
    line [46, 49, 51, 53, 57]
```

2026-12-02 46 → 2026-12-09 57（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b049467489b3` · [字段定义](../../DATASET.md)*
