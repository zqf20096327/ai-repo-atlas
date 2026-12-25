# Hellisotherpeople/Constrained-Text-Generation-Studio

⭐ 219 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Hellisotherpeople/Constrained-Text-Generation-Studio) · 个人维护

**为诗人与创作者提供基于约束过滤的语言模型写作辅助工具**

桌面 GUI 应用（DearPyGui 构建）：让用户加载任意 HuggingFace 因果语言模型，在每步采样前对违反约束的 token 做过滤或惩罚，支持 21 种约束（词汇、语音、语义、结构 4 类）任意组合，并提供渐进松弛、软约束、回溯三种机制避免候选词耗尽。面向休闲语言学家、诗人、创意写作者与研究者。Python 3.10+ 运行，推荐 CUDA GPU，默认模型 EleutherAI/pythia-1b。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 种约束过滤器，支持任意组合同时应用
- 渐进松弛 + 软约束 + 回溯机制解决候选词耗尽问题
- 支持任意 HuggingFace 因果语言模型，32/16/8-bit 精度加载
- 基于 CMU 发音词典的韵律/音节/韵脚约束

## 适用场景

- 写包含字母限制或押韵要求的诗
- 研究语言模型在约束条件下的生成能力
- 借助回文、变位词等结构约束做文字游戏创作

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: **Constrained Text Generation Studio** (CTGS) is an AI writing assistant for recreational linguists, poets, creative
> L15: At each generation step, a language model samples from a probability distribution over its entire vocabulary. **CTG
> L38: CTGS supports any causal language model available on HuggingFace, with support for 32-bit, 16-bit, and 8-bit precis

## 星数曲线

```mermaid
xychart-beta
    title "Hellisotherpeople/Constrained-Text-Generation-Studio 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 217 --> 220
    line [218, 219, 219]
```

2026-12-21 218 → 2026-12-25 219（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a86dfb6aae1a` · [字段定义](../../DATASET.md)*
