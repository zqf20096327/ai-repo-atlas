# dynaroars/dig

⭐ 61 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dynaroars/dig) · [官网](https://dig.roars.dev/) · 个人维护

**面向科研人员的数值不变式推断工具，从 C 程序与执行轨迹生成不变式**

DIG 从 C 程序源码或执行轨迹（csv 文件）中推断数值不变式，支持非线性/线性等式、区间与八边形不等式、min/max 析取、同余关系、数组嵌套关系与递推式等形式。C 源码模式下用内建符号执行引擎收集符号态，并用 Z3 验证候选、剔除伪不变式；可选 LLM 模式让 Gemini 提议候选，再经 Z3 检查保证可靠性。被用于程序验证、复杂度分析、终止性分析等研究，并提供 NLA 基准程序集供 SV-COMP 等使用。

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

- 支持非线性等式、八边形不等式、min/max 析取、同余与数组嵌套关系等多种不变式形式
- 基于符号执行与 Z3 的候选验证，可剔除仅拟合轨迹的伪结果
- 可选神经符号模式：LLM 提议候选、Z3 验证，CEGIR 循环反馈反例
- 产出 NLA 非线性不变式基准程序集，被 SV-COMP 采用

## 适用场景

- 从 C 程序中推断循环不变式与后置条件用于验证
- 对程序运行轨迹做纯动态不变式推断
- 推断递归程序的递推关系用于复杂度分析
- 为程序验证研究提供非线性不变式基准程序

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L190: DIG can optionally use an LLM to *propose* candidate invariants, which DIG then
> L194: (propose → verify → feed counterexamples back). So **soundness does not depend on

## 星数曲线

```mermaid
xychart-beta
    title "dynaroars/dig 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-23", "2027-01-02"]
    y-axis "stars" 59 --> 62
    line [60, 61, 61]
```

2026-12-03 60 → 2027-01-02 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `544abe595947` · [字段定义](../../DATASET.md)*
