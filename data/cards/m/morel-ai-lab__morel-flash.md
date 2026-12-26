# morel-ai-lab/morel-flash

⭐ 96 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/morel-ai-lab/morel-flash) · [官网](https://morel.run) · 组织维护 · 中文 README

**为语言模型研究者提供线性时间注意力替代架构的开源研究代码**

MoreL AI 发布的线性时间语言模型架构研究仓库：在半数层用 delta-rule 矩阵记忆替代全注意力，配合 alpha 下限 0.9 的衰减门控与半数滑窗注意力层的混合布局，状态与每 token 更新复杂度为序列长度 O(1)。当前为 research release：论文与数学验证代码公开，权重与训练数据未发布，0.3B 模型正在 AMD ROCm 硬件上预训练（约 35%）。README 明确声明未在真实文本上超过 Transformer（seq 2048 仍落后）。提供 pytest 测试套件与复现文档，但完整 bake-off 需未公开的内部 Rust binary。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- delta-rule 矩阵记忆：固定大小每头状态，每 token 常数时间更新，无 KV cache 增长
- 衰减门控 alpha 下限 0.9，长训练预算无 NaN
- 混合布局：一半滑窗注意力层 + 一半 delta-memory 层
- 公开论文、数学验证脚本与 pytest 测试，含负结果文档

## 适用场景

- 复现/验证线性注意力架构的数学实现
- 研究 delta-rule 记忆层与滑窗注意力的混合设计
- 跟踪 0.3B 模型预训练进展与结果更新

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: Open linear-time language model research by MoreL AI / 墨理AI.
> L9: **Bind, don't attend.** MoreL Flash replaces full attention in half its layers
> L46: - **Scale of the current model** — 16 heads, d = 1024, 20 layers, ~0.3B

## 星数曲线

```mermaid
xychart-beta
    title "morel-ai-lab/morel-flash 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 127
    line [13, 44, 78, 110, 117, 95, 96, 96]
```

2026-12-18 13 → 2026-12-26 96（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a47a39370ce9` · [字段定义](../../DATASET.md)*
