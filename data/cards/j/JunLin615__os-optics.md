# JunLin615/os-optics

⭐ 90 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/JunLin615/os-optics) · [官网](https://opensci-optics.com/) · 个人维护 · 中文 README

**面向工程师与编码 agent 的本地光学设计与物理仿真引擎**

MIT 许可的纯 Python 光学设计与仿真引擎：支持多片成像镜头、折反式望远镜与 160+ 元件自由空间量子光路的设计，提供 3D 光线追迹、高斯光束传播、偏振与干涉分析、PSF/MTF、鬼像与腔体计算。仿真核心无状态、无 I/O、无许可锁，可通过 Python API、JSON 结构化 CLI 或编码 agent 驱动；附带 3,000+ 真实元件离线目录与 3D 查看器。面向光学工程师与科研用户，中文英文文档齐备，pip 安装即可运行，无需编译或 GPU。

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

- 无状态仿真核心支持多进程并行与多 agent 并发探索，以 JSON/SHA-256 哈希保证可复现
- 3,000+ 真实光学元件离线目录，支持非球面/自由曲面自定义与 CSV 处方导入
- 计算结果标注 value_basis（MODEL/LOWER_BOUND/UPPER_BOUND/ESTIMATE），超范围目标标记 INDETERMINATE
- 通过 interop 数据契约对接衍射、量子光子学与优化库（LightPipes/Perceval/SciPy 等）

## 适用场景

- 设计多片成像镜头并做蒙特卡洛公差分析
- 搭建自由空间量子光学实验台并验证光束指向稳定性
- 让编码 agent 通过 CLI 自动化搜索与评估镜头方案
- 离线查询真实光学元件参数并导出 ZMX/CSV 文件

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L27: **OS Optics** (`os-optics`) is a deterministic, local-first Python optical design and physical simulation engine re
> L46: - **Natively parallel & built for multi-agent swarms** — The simulation core is completely stateless, I/O-free, and
> L50: - **Agent-native CLI & in-memory evaluation loops** — Every command speaks structured JSON with self-describing sch

## 星数曲线

```mermaid
xychart-beta
    title "JunLin615/os-optics 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 42 --> 94
    line [46, 49, 51, 53, 57, 62, 64, 67, 69, 72, 74, 77, 79, 84, 85, 90]
```

2026-12-02 46 → 2026-12-24 90（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e0c86dedfa46` · [字段定义](../../DATASET.md)*
