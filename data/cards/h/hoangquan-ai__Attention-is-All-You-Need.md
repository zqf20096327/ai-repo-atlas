# hoangquan-ai/Attention-is-All-You-Need

⭐ 8 · Jupyter Notebook · MIT · 推送 2026-12-26 · [GitHub](https://github.com/hoangquan-ai/Attention-is-All-You-Need) · [官网](https://arxiv.org/abs/1706.03762) · 个人维护 · 中文 README

**从零用 PyTorch 实现 Transformer 的 10 讲教学库**

按 Vaswani 等 2017 年论文逐步实现 Transformer 架构的 PyTorch 教学项目：src/ 提供嵌入、注意力、层、完整 Transformer 与训练演示模块，配套 10 个 Jupyter Notebook 讲义，按直觉→手算示例→逐行代码→论文对照的顺序自底向上讲解；实现缩放点积注意力、多头注意力、正弦位置编码、Noam 学习率调度等，并附原论文 PDF 与 Copy Task 训练演示脚本。安装方式为 clone 仓库后 pip 安装依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个逐步构建每个组件的 Jupyter Notebook 讲义
- src/ 模块化实现注意力、层、Transformer 与贪心解码
- 自包含的 Copy Task 训练演示脚本验证端到端流程
- 附原论文 PDF 与裁剪插图（paper/）

## 适用场景

- 跟着讲义从零理解 Transformer 每个组件
- 将 src/ 模块作为参考实现用于学习注意力机制
- 运行 Copy Task 演示验证训练与解码流程

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L11: A clean, modular, beginner-to-intermediate PyTorch implementation of the **Transformer** architecture from the semi
> L74: ├── notebook/                                                      # 10 step-by-step interactive lectures
> L81: Each notebook follows a bottom-up pedagogical workflow designed for deep understanding:

## 星数曲线

```mermaid
xychart-beta
    title "hoangquan-ai/Attention-is-All-You-Need 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 9
    line [5, 7, 8, 8]
```

2026-12-16 5 → 2027-01-01 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3fc37392574f` · [字段定义](../../DATASET.md)*
