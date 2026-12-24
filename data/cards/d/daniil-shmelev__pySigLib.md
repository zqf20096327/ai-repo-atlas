# daniil-shmelev/pySigLib

⭐ 28 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/daniil-shmelev/pySigLib) · [官网](https://pysiglib.readthedocs.io) · 个人维护

**面向深度学习与时间序列研究者的 rough path 签名计算库**

pySigLib 将路径签名、log-signatures、branched signatures 与 signature kernels 汇总到一个加速计算工具包，通过 pip 安装，支持 NumPy、PyTorch 与 JAX 三种后端，在 PyTorch/JAX 下提供自动微分（含 jit/vmap/grad），底层为多线程 C++ 或原生 CUDA 执行，计算在输入所在设备上运行。另有提供 CPU/CUDA 库的 Julia 封装，无需 Python 或编译器。论文以 arXiv 预印本形式给出引用条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一工具包覆盖 signatures、log-signatures、branched signatures、signature kernels
- NumPy/PyTorch/JAX 支持，PyTorch 与 JAX 下自动微分及 jit/vmap
- 多线程 C++ 与原生 CUDA 加速，输入在哪个设备即在哪个设备计算
- 签名流支持在线更新与常数时间区间查询

## 适用场景

- 在 PyTorch/JAX 模型中把签名运算作为可微分层使用
- 对时间序列数据计算 signature kernels 作为核方法与度量
- GPU 上批量计算长序列的签名特征

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17: pySigLib brings path signatures, log-signatures, branched signatures, and
> L19: PyTorch, and JAX support, with automatic differentiation for PyTorch and
> L53: - A unified toolkit for rough path computations - signatures, log-signatures, branched signatures, and signature ke

## 星数曲线

```mermaid
xychart-beta
    title "daniil-shmelev/pySigLib 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-25 28 → 2026-12-24 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bfbddc1ed3f8` · [字段定义](../../DATASET.md)*
