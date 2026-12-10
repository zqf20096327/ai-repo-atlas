# aimacode/aima-lisp

⭐ 444 · Common Lisp · MIT · 推送 2026-12-02 · [GitHub](https://github.com/aimacode/aima-lisp) · [官网](https://aima.cs.berkeley.edu/) · 组织维护

**AIMA 教材算法的 Common Lisp 实现代码库**

Russell 与 Norvig《人工智能：一种现代方法》教材的官方配套代码，是该书的原始代码库（1995 年，最后版本 2002 年），第 4 版算法已补充在原代码旁。安装方式为将仓库放入 ASDF 系统路径或手工注册 aima.asd 后加载系统，支持 SBCL 下一键运行测试；也可不用 ASDF 直接加载 aima.lisp。README 提供按教材章节排列的算法索引表，覆盖智能体、搜索、博弈、CSP、逻辑、规划、不确定推理与多智能体等章节，并链接 aima-pseudocode 中的对应伪代码。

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

- 覆盖教材 2-18 章算法的 Common Lisp 实现，每行含图号、函数与测试文件
- ASDF 系统加载，SBCL 一条命令运行全部测试
- 算法索引表与 aima-pseudocode 伪代码仓库相互链接
- 支持不带 ASDF 的直接加载与按子系统加载（如 aima-load 'search）

## 适用场景

- 阅读教材时运行对应章节的算法实现与测试示例
- 查找某个书中算法（如 A*、WALKSAT、GraphPlan）的 Lisp 代码
- 在 SBCL 环境中加载子系统做教学演示

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Common Lisp code for the book *Artificial Intelligence: A Modern Approach*.
> L5: This was the original code base of the book (1995), written for its earlier editions (the last version is from 2002)
> L24: The table has one row per algorithm, in the order of the book, and the same rows in all the aimacode repositories. 

## 星数曲线

```mermaid
xychart-beta
    title "aimacode/aima-lisp 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-10"]
    y-axis "stars" 443 --> 445
    line [444, 444]
```

2026-11-30 444 → 2026-12-10 444（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ab2a439b35b6` · [字段定义](../../DATASET.md)*
