# JunLin615/os-optics

⭐ 69 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/JunLin615/os-optics) · [官网](https://opensci-optics.com/) · 个人维护 · 中文 README

**给工程师与 AI 编码代理的本地 Python 光学设计与仿真引擎**

MIT 许可的本地优先光学设计与物理仿真引擎，可在 Python、CLI 或编码代理中驱动：设计多片成像镜头、折反望远镜与百元件自由空间量子光路；执行 3D 光线追迹、高斯光束传播、偏振/干涉/PSF/MTF/鬼像/腔分析。仿真核心无状态、无 I/O、无许可锁，输出结构化 JSON 并附 SHA-256 哈希，便于并行进程与多代理蜂群并发探索后合并比较。每个数值标注 value_basis（模型值/上下界/估计），超出模型范围标记 INDETERMINATE。依赖仅 numpy/scipy/pydantic/shapely，Python 3.11+。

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

- 无状态仿真核心支持多进程与多代理蜂群并行，JSON 输出+SHA-256 哈希保证可复现
- 内置 3,000+ 真实元件离线目录，支持非球面/自由曲面/GRIN/晶体等自定义处方
- interop 数据契约对接衍射、量子光子学与优化库（LightPipes/Perceval/SciPy 等）
- value_basis 机制显式标注数值的模型有效性与边界

## 适用场景

- 在 Python/CLI 中完成成像镜头处方设计与公差蒙特卡洛分析
- 构建冷原子自由空间量子光路的 3D 布局与对准容差仿真
- 让编码代理批量并行探索镜头拓扑并客观比较候选方案
- 与衍射/量子光子学 Python 库交接光场或线性光学网络

## 场景标签

 · 领域:科研工程仿真/光学设计

## 证据(README 行号)

> L27: **OS Optics** (`os-optics`) is a deterministic, local-first Python optical design and physical simulation engine re
> L51: - **Ultra-light pure Python core** — Installs in seconds on Windows, macOS, and Linux (Python 3.11+) with only `num

## 星数曲线

```mermaid
xychart-beta
    title "JunLin615/os-optics 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 44 --> 71
    line [46, 49, 51, 53, 57, 62, 64, 67, 69]
```

2026-12-02 46 → 2026-12-17 69（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e6527f93bd54` · [字段定义](../../DATASET.md)*
