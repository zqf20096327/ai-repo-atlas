# aimacode/aima-scala

⭐ 90 · Scala · MIT · 推送 2026-12-23 · [GitHub](https://github.com/aimacode/aima-scala) · [官网](https://aima.cs.berkeley.edu/) · 组织维护

**AIMA 教材算法的 Scala 实现库，供学习者对照使用**

Russell 与 Norvig 所著《人工智能：一种现代方法》中算法的 Scala 实现，与 aima-pseudocode 仓库的伪ocode 按图号一一对应，覆盖搜索、博弈、CSP、逻辑推理、规划、概率推理、HMM/滤波、MDP 等章节。代码同时面向 JVM 与 Scala.js 交叉构建，可作为 sbt 库被其他项目引用，每个算法附带 ScalaTest 测试。需 JDK 11 与 sbt 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按教材章节组织 100+ 算法索引表，与第 3/4 版图号及伪ocode 链接对应
- 每个算法附 ScalaTest 测试用例
- JVM 与 Scala.js 双平台交叉构建
- 经 publishLocal 后可作为 io.github.aimacode 库依赖

## 适用场景

- 配合 AIMA 教材学习算法时对照 Scala 实现
- 需要现成实现来验证教材伪ocode 的行为
- 在 Scala 项目中复用搜索、CSP、贝叶斯推理等算法

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Scala code for the book *Artificial Intelligence: A Modern Approach*.
> L20: The table has one row per algorithm, in the order of the book, and the same rows in all the aimacode repositories. 

## 星数曲线

```mermaid
xychart-beta
    title "aimacode/aima-scala 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-25"]
    y-axis "stars" 89 --> 91
    line [90, 90]
```

2026-11-30 90 → 2026-12-25 90（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7caf7bbe7df8` · [字段定义](../../DATASET.md)*
