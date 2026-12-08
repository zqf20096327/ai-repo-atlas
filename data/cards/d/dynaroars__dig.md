# dynaroars/dig

⭐ 60 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/dynaroars/dig) · [官网](https://dig.roars.dev/) · 组织维护

**面向程序验证研究者的数值不变式自动推断工具**

DIG 从程序执行轨迹（CSV）或 C 源代码中推断数值不变式（循环不变式、后置条件等），支持非线性等式、八边形/区间不等式、min/max 析取、同余关系、数组嵌套关系等形式。默认通过符号执行收集符号状态并用 Z3 验证，保证结果无伪；也可用 `-noss` 走纯动态模式。LLM（Gemini）仅作为候选提议者参与实验性的神经符号模式，所有报告的不变式仍经 Z3 检查。依赖 Python/Sympy/Numpy/Z3，分析 .c 程序需要 gcc。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持非线性等式、八边形不等式、同余、数组嵌套等多种数值不变式形式
- 符号执行 + Z3 验证保证不变式可靠性，纯轨迹模式可能产生伪结果
- LLM 仅提议候选不变式的 CEGIR 循环，可靠性不依赖 LLM
- 附带 NLA 非线性基准程序集，被 SV-COMP 使用

## 适用场景

- 为循环和函数出口自动生成循环不变式与后置条件
- 程序正确性/安全性验证与终止性分析研究
- 从执行轨迹推断变量间的数值关系做程序理解
- 为程序验证竞赛提供非线性基准程序

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L19: **DIG** is an _invariant generation_ tool that discovers program properties at _arbitrary_ program locations (e.g.,
> L170: DIG can optionally use an LLM to *propose* candidate invariants, which DIG then
> L175: the LLM** — it can hallucinate and still never produces a false invariant. The

## 星数曲线

```mermaid
xychart-beta
    title "dynaroars/dig 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-12-08"]
    y-axis "stars" 58 --> 61
    line [59, 60, 60]
```

2026-11-08 59 → 2026-12-08 60（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `cc2292f2b21e` · [字段定义](../../DATASET.md)*
