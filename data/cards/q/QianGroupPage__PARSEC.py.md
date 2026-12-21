# QianGroupPage/PARSEC.py

⭐ 21 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/QianGroupPage/PARSEC.py) · [官网](https://onlinelibrary.wiley.com/doi/10.1002/jcc.70482) · 组织维护

**科研用实空间 Kohn-Sham DFT 的 Python 求解器，机器学习电荷密度加速**

PARSEC Fortran 代码算法的 Python 原生实现：读取 PARSEC 格式的 parsec.in 输入与范数守恒赝势文件，执行孤立体系的实空间 Kohn-Sham DFT 计算，运行时不依赖 Fortran、MPI 或原 PARSEC 可执行文件。输出 parsec.out 文本结果并可将数组存为 npz 归档。支持 CPU/SciPy、C++/OpenMP 原生扩展与 NVIDIA GPU（CuPy）三种后端，自动选择可用组合；提供对称性检测、多 GPU 划分与 Slurm/PBS 集群环境变量适配；原生扩展需 C++17 编译器与 CMake 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接读取 PARSEC parsec.in 与 *_POTRE.DAT 赝势，运行时不调用 Fortran/MPI
- 三种执行后端：SciPy（纯 CPU）、C++/OpenMP 原生扩展、CuPy 纯 GPU，--device/--backend 可控
- 自动检测对称性并缓存对称映射与算子
- 适配 Slurm/PBS 等调度器的 CPU/GPU 可见性约定，支持单进程多 GPU

## 适用场景

- 计算孤立分子或纳米体系的 Kohn-Sham DFT 电子结构
- 在集群上提交多 GPU SCF 计算作业
- 复用已有 PARSEC 输入文件而无需 Fortran 环境
- 对比不同后端（scipy/native/cupy）的计算结果

## 场景标签

 · 领域:计算化学/电子结构模拟

## 证据(README 行号)

> L3: PARSEC.py is a native Python implementation of isolated, real-space
> L97: The same command runs on a CPU and on a GPU. By default (`--device auto`) it
> L179: |`--backend auto\|scipy\|native\|cupy`|Which implementation executes, for controlled comparisons: `scipy` and `nat

## 星数曲线

```mermaid
xychart-beta
    title "QianGroupPage/PARSEC.py 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-07", "2026-12-13", "2026-12-21"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-22 19 → 2026-12-21 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1b08ee26f370` · [字段定义](../../DATASET.md)*
