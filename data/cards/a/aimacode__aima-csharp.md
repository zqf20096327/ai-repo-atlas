# aimacode/aima-csharp

⭐ 194 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/aimacode/aima-csharp) · [官网](https://aima.cs.berkeley.edu/) · 组织维护

**AIMA 教材 AI 算法书的 C# 参考实现库**

Russell 和 Norvig《人工智能：一种现代方法》书中算法的 C# 实现库，按书章节顺序组织算法索引，覆盖搜索、博弈（含蒙特卡洛树搜索）、约束满足、命题与一阶逻辑推理、贝叶斯网络推断、HMM 与粒子滤波、规划、MDP 与博弈论等章节；每个算法对应书中的图号或节号，并提供 xUnit 测试项目验证。数据集来自 aima-data 子模块，需 .NET SDK 10 或更高版本，通过 git clone 克隆后用 dotnet 运行测试。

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

- 按 4th/3rd 版图号与节号对应书中全部算法，索引链接 aima-pseudocode 伪代码
- 覆盖搜索、博弈、CSP、逻辑推理、概率推断、规划、MDP 等章节算法
- 提供 xUnit 测试项目，每个算法有对应测试文件
- 数据集来自 aima-data git 子模块

## 适用场景

- 跟随 AIMA 教材学习时对照 C# 代码理解算法
- 课程作业或教学中使用教材算法的标准实现
- 在自己的 .NET 项目中引用搜索/概率推断等算法实现

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: C# code for the book *Artificial Intelligence: A Modern Approach*.
> L23: The table has one row per algorithm, in the order of the book, and the same rows in all the aimacode repositories. 
> L7: The code needs the .NET SDK 10 or later. The library is the project `aima` (namespaces `aima.core...`), and its test

## 星数曲线

```mermaid
xychart-beta
    title "aimacode/aima-csharp 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-24"]
    y-axis "stars" 188 --> 195
    line [189, 190, 191, 192, 194, 194]
```

2026-11-30 189 → 2026-12-24 194（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4ea8cdde4d47` · [字段定义](../../DATASET.md)*
