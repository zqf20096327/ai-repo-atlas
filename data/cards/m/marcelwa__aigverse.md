# marcelwa/aigverse

⭐ 96 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/marcelwa/aigverse) · [官网](https://aigverse.readthedocs.io/) · 个人维护

**给 Python 用户提供逻辑网络综合与优化的封装库**

将 EPFL Logic Synthesis Libraries（mockturtle/kitty/lorina）等 C/C++ 后端经 nanobind 封装为 Python 接口，提供 AIG/k-LUT 网络构建与遍历、逻辑优化（resubstitution、refactoring、rewriting、balancing）、SAT 等价性检查、随机与结构化电路生成、EPFL 基准套件按需加载，以及 AIGER/Verilog/PLA 等格式读写。可选 adapters extra 将 AIG 导出为 NetworkX 图与 NumPy 数组供 ML 流水线使用；ABC 优化脚本集成依赖用户自装的 abc 可执行文件。当前处于早期开发阶段，API 可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 封装 C/C++ 后端提供 Python 接口的 AIG 构建与优化
- 支持 AIGER/Verilog/PLA/BLIF 等格式读写与 SAT 等价性检查
- 可选 adapters 将 AIG 转为 NetworkX 图/NumPy 数组供 ML 流水线
- EPFL 基准套件按需下载与本地缓存

## 适用场景

- 在 Python 中构建和操作与或反相器图（AIG）
- 对逻辑网络执行优化与等价性检查流程
- 把电路导出为图/数组表示用于机器学习实验
- 复现或驱动 ABC 的 resyn2 等优化脚本

## 场景标签

 · 领域:EDA/逻辑综合

## 证据(README 行号)

> L20: `aigverse` is an open-source infrastructure project that brings mature logic synthesis capabilities into
> L42: - **ML/Data Science Interoperability**: Optional adapters for graph and array representations used in Python data
> L46: - **ABC Integration**: Optionally run ABC optimization scripts such as `resyn2`

## 星数曲线

```mermaid
xychart-beta
    title "marcelwa/aigverse 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-10", "2026-12-25", "2026-12-29"]
    y-axis "stars" 92 --> 97
    line [93, 94, 95, 96, 96]
```

2026-11-30 93 → 2026-12-29 96（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `1f64bba1252f` · [字段定义](../../DATASET.md)*
