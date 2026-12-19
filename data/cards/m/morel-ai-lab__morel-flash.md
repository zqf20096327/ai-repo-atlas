# morel-ai-lab/morel-flash

⭐ 44 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/morel-ai-lab/morel-flash) · [官网](https://morel.run) · 组织维护 · 中文 README

**线性时间语言模型的开放研究：复现实验脚本与论文**

MoreL AI / 墨理AI 发布的线性时间语言模型研究仓库，机制为 delta-rule 矩阵记忆 + 衰减门控 + 半滑动窗口注意力。README 给出合成召回与真实文本的实验指标（seq4096 下与 Transformer 的 val 损失对比）。仓库包含论文（paper/morel-flash.md 及博客链接）与 code/ 下的可复现实验脚本（不含权重与数据），通过 pip 安装依赖后运行数学验证与 runner 脚本复现。采用自定义 MoreL Open License v1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- delta-rule 矩阵记忆 + 衰减门控 + 半滑动窗口注意力机制
- 提供可复现实验脚本（不含权重与数据）
- 论文随仓库提供并附博客链接

## 适用场景

- 复现论文中的线性注意力实验结果
- 研究 delta-rule 矩阵记忆机制
- 在自有实验中对比线性注意力与 Transformer 表现

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: Open linear-time language model research by MoreL AI / 墨理AI.
> L12: - `code/` — reproducible experiment scripts (no weights, no data)
> L16: pip install -r code/requirements.txt

## 星数曲线

```mermaid
xychart-beta
    title "morel-ai-lab/morel-flash 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 10 --> 47
    line [13, 44]
```

2026-12-18 13 → 2026-12-19 44（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6fcdc415dcb8` · [字段定义](../../DATASET.md)*
