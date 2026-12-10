# systems-mechanobiology/DeTime

⭐ 54 · Jupyter Notebook · BSD-3-Clause · 推送 2026-11-04 · [GitHub](https://github.com/systems-mechanobiology/DeTime) · [官网](https://systems-mechanobiology.github.io/DeTime/) · 组织维护

**给研究人员/开发者的统一 Python 时序分解库（API+CLI）**

DeTime 是开源 Python 时序分解工具包，通过统一入口 decompose()、共享配置模型与标准化结果契约，把 SSA、STD、STDR、MSSA 等多种分解方法整合在同一软件面上，含 C++ 原生加速路径与多变量工作流。提供 detime CLI（run/batch/profile/schema/recommend/benchmark）、JSON Schema 机器可读输出、方法动图讲解与跨包对比文档；可选 extras 扩展 EMD、神经分解块等。基准方法拆分至 companion 仓库，legacy tsdecomp 入口在 0.2.0 计划移除。面向需要可复现分解流程的科研与数据开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 decompose() 入口与统一 DecompositionConfig/DecompResult 契约
- C++ 原生加速路径（SSA/STD/STDR/MSSA/VMD 等）
- CLI 与 JSON Schema 机器可读输出（full/summary/meta 导出模式）
- 附方法四步 GIF 动图讲解与跨包对比证据文档

## 适用场景

- 把分散在 notebook 里的时序分解流程统一到一个可复现工作流
- 需要趋势/季节/残差分解结果带元数据与 JSON Schema 供下游程序消费
- 对比 STL、EMD、小波等方法在不同场景的适用性
- 复现 TSDecompose ICML 基准并生成结果工件

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: DeTime is an open-source Python time-series decomposition toolkit with a CLI for
> L74: - one `decompose()` entrypoint,
> L90: - `SSA`

## 星数曲线

```mermaid
xychart-beta
    title "systems-mechanobiology/DeTime 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-11-11 54 → 2026-12-10 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fdbdd75ada1a` · [字段定义](../../DATASET.md)*
