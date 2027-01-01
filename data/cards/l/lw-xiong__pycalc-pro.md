# lw-xiong/pycalc-pro

⭐ 12 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lw-xiong/pycalc-pro) · 个人维护

**面向 AI 工作流的 Python 数学计算引擎库**

提供算术、超越函数、物理计算、单位换算与数列运算的 Python 库，统一经 PyCalcAI 接口调用，另带 pycalc CLI。表达式经 ast.parse 与白名单 AST walker 求值而非 eval，面向运行 LLM 生成表达式的场景。默认以 NumPy/Python 执行，numba 与 cupy 为可选加速器，未安装时回退到 NumPy 路径。运行时依赖 numpy、scipy、pint，BSD 3-Clause 许可，附带 70 个测试与 CI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 白名单 AST 求值器解析表达式，不用 eval
- PyCalcAI 单一接口 + pycalc 命令行两种调用方式
- Numba/CuPy 可选加速，缺失时自动回退 NumPy
- 70 个 pytest 测试并接入 CI

## 适用场景

- 让 LLM 生成的数学表达式在白名单求值器中安全执行
- 在 Python 项目中做物理量计算与单位换算
- 批处理数值计算并用 Numba/CuPy 加速

## 场景标签

 · 领域:开发者工具/数值计算库

## 证据(README 行号)

> L11: acceleration — designed to be simple to import and easy to integrate into AI workflows.
> L89: A high-performance Python math engine for AI systems: arithmetic, transcendental functions, physics, unit conversio
> L91: **Is PyCalc Pro safe to run LLM-generated expressions?**

## 星数曲线

```mermaid
xychart-beta
    title "lw-xiong/pycalc-pro 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-30 12 → 2027-01-01 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `deb96e82d532` · [字段定义](../../DATASET.md)*
