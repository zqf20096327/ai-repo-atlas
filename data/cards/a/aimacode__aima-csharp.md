# aimacode/aima-csharp

⭐ 194 · C# · MIT · 推送 2026-12-02 · [GitHub](https://github.com/aimacode/aima-csharp) · [官网](https://aima.cs.berkeley.edu/) · 组织维护

**AIMA 教材算法的 C# 参考实现库**

Russell 与 Norvig 教材《人工智能：一种现代方法》算法的 C# 实现，按书中章节组织为算法索引表，覆盖搜索、博弈（Minimax、Alpha-Beta、MCTS）、约束满足、命题与一阶逻辑推理、贝叶斯推断、HMM 与粒子滤波、规划、马尔可夫决策过程、博弈论与决策树学习等主题。以 .NET 类库（aima 项目）形式提供，配套 xUnit 测试项目与 aima-data 子模块数据集；要求 .NET SDK 10 或更高版本。通过 git clone 拉取源码后可用 dotnet test 运行测试。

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

- 按教材 4th/3rd 版图号索引的算法实现表，覆盖搜索/逻辑推理/概率推断/规划/机器学习
- 附 xUnit 测试项目，可用 dotnet test 验证
- 数据集来自 aima-data 子模块
- 算法伪代码链接至 aima-pseudocode 仓库

## 适用场景

- 配合教材学习时在 C# 中查阅与运行各章算法实现
- 为 AI 课程作业提供搜索、CSP、贝叶斯网络等算法基础代码
- 通过测试用例理解各算法的行为与边界条件

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: C# code for the book *Artificial Intelligence: A Modern Approach*.
> L23: The table has one row per algorithm, in the order of the book, and the same rows in all the aimacode repositories. 

## 星数曲线

```mermaid
xychart-beta
    title "aimacode/aima-csharp 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-12"]
    y-axis "stars" 188 --> 195
    line [189, 190, 191, 192, 194, 194]
```

2026-11-30 189 → 2026-12-12 194（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7309d24a8afb` · [字段定义](../../DATASET.md)*
