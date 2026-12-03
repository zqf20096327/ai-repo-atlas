# aimacode/aima-lisp

⭐ 444 · Common Lisp · MIT · 推送 2026-12-02 · [GitHub](https://github.com/aimacode/aima-lisp) · [官网](https://aimacode.github.io/aima-lisp/) · 组织维护

**AIMA 教材算法的 Common Lisp 参考实现**

Russell 与 Norvig 所著《人工智能：一种现代方法》配套的 Common Lisp 代码库，原为 1995 年版教材的原始代码（最后版本为 2002 年），并补充了第 4 版的算法。按教材章节收录算法实现：搜索（A*、爬山、遗传算法、MCTS）、约束满足（AC-3、回溯、Min-Conflicts）、逻辑推理（归结、DPLL、WALKSAT）、规划（GRAPHPLAN、偏序规划）、不确定性推理（贝叶斯枚举、粒子滤波、HMM、卡尔曼滤波）、决策与博弈（Minimax、Alpha-Beta、纳什均衡）等，每行条目链接到 aima-pseudocode 伪代码并对应测试文件，通过 ASDF 加载并附带测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 覆盖教材第 2-18 章算法实现，每条目对应第 4 版图号/章节号
- 与 aima-pseudocode 伪代码仓库和 aimacode 系列仓库条目对齐
- 通过 ASDF 加载系统并运行测试，也支持无 ASDF 直接加载
- 按子系统分别组织测试（search/logic/planning/uncertainty 等）

## 适用场景

- 配合《人工智能：一种现代方法》教材学习算法实现
- 查阅搜索、逻辑、规划等经典算法的 Common Lisp 代码
- 运行仓库自带测试验证各算法行为

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Common Lisp code for the book *Artificial Intelligence: A Modern Approach*.
> L5: This was the original code base of the book (1995), written for its earlier editions (the last version is from 2002)
> L22: ## Index of algorithms

## 星数曲线

```mermaid
xychart-beta
    title "aimacode/aima-lisp 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-03"]
    y-axis "stars" 443 --> 445
    line [444, 444]
```

2026-11-30 444 → 2026-12-03 444（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `726b460b6cfb` · [字段定义](../../DATASET.md)*
