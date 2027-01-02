# rssr25/sys1bench

⭐ 12 · Python · Apache-2.0 · 推送 2026-09-29 · [GitHub](https://github.com/rssr25/sys1bench) · [官网](https://pypi.org/project/sys1bench/) · 个人维护

**System One 决策模型的基准评测库**

sys1bench 面向 Jev、Laya、Kev 等 typed System One 决策模型的评测基准：模型读取状态块与类型化问题，单次前向返回答案分布，不生成文本。基准测量校准度（相对噪声底线）、问题措辞敏感度、选择性预测、序数保真、批量干扰与鲁棒性，测试项标签遵循声明策略，无法被记忆。托管模型仅需配置文件接入，其他模型继承 BaseAdapter 注册。以 Python 包形式提供，含 HTML 报告生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 政策标注生成的测试项，标签不可被记忆
- ECE 除以完美校准模型的噪声底线做归一化
- 支持托管 JSON API 模型仅需配置文件接入
- 响应缓存可离线复现，serving 设备逐行记录

## 适用场景

- 评测 System One 决策模型的校准与鲁棒性
- 比较多个决策模型在相同生成清单上的表现
- 接入自有模型进行套件 A–I 评测并生成报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8:  A benchmark for typed System One decision models
> L11: System One models read a block of state plus typed questions and return a probability distribution over the answers
> L14: pip install sys1bench

## 星数曲线

```mermaid
xychart-beta
    title "rssr25/sys1bench 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [11, 12, 14, 13, 12, 12]
```

2026-12-20 11 → 2027-01-02 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2238c6298cad` · [字段定义](../../DATASET.md)*
