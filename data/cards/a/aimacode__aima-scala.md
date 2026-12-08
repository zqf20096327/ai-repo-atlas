# aimacode/aima-scala

⭐ 90 · Scala · MIT · 推送 2026-12-02 · [GitHub](https://github.com/aimacode/aima-scala) · [官网](https://aima.cs.berkeley.edu/) · 组织维护

**AIMA 教材算法的 Scala 实现：为学习者复现书中算法**

aimacode 组织下《人工智能：一种现代方法》一书的 Scala 实现库，按书中章节顺序以表格索引各算法及其对应代码与测试，覆盖搜索、博弈、约束满足、逻辑推理、规划、贝叶斯网络、时序模型、马尔可夫决策过程等部分。需 JDK 11 与 sbt，跨构建 JVM 与 Scala.js，通过 sbt test 运行测试，publishLocal 后可作为库被其他 sbt 项目引用，与 aima-pseudocode 仓库的伪代码相互链接。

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

- 按教材章节组织的算法索引表，每行对应代码与测试
- 覆盖搜索、CSP、逻辑、规划、概率推理、MDP 等多章算法
- 交叉构建 JVM 与 Scala.js，publishLocal 后可作依赖引用
- 算法名链接到 aima-pseudocode 的伪代码

## 适用场景

- 学习 AIMA 教材时对照 Scala 代码理解算法实现
- 在 JVM 或 Scala.js 项目中引用书中算法实现
- 通过 sbt 测试验证各算法行为

## 场景标签

 · 领域:教育/人工智能算法

## 证据(README 行号)

> L3: Scala code for the book *Artificial Intelligence: A Modern Approach*.
> L20: The table has one row per algorithm, in the order of the book, and the same rows in all the aimacode repositories. 

## 星数曲线

```mermaid
xychart-beta
    title "aimacode/aima-scala 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-08"]
    y-axis "stars" 89 --> 91
    line [90, 90]
```

2026-11-30 90 → 2026-12-08 90（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `467c608ebbe2` · [字段定义](../../DATASET.md)*
