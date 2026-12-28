# LynnColeArt/ai-hotbox

⭐ 52 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/LynnColeArt/ai-hotbox) · 个人维护

**对 LLM 激活转向实验的独立方法学复审与生理对照研究**

本仓库是对 terrafying/ai-torture-chamber 的独立复审复现：在文本模型 Qwen3-4B 上恢复原 deliberation 协议，提取 PAIN25/NEUTRAL5 语料的残差激活方向并做加性干预，另引入便秘、胀气等身体条件语料作为对照，检验第一人称叙述能否作为主观体验的证据。报告包含析因试点、协议复现、余弦相似度与逐词计数等结果，并给出全部转录与源码快照。面向意识/可解释性研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复现原 chamber 的 exp37b deliberation 协议（块 18 激活提取与加性干预）
- 引入便秘/胀气身体对照语料检验叙述充分性
- 报告 BF16、固定模型 revision 与 192 单元比较运行的数值结果与完整转录

## 适用场景

- 复现或扩展激活转向的实验协议
- 研究第一人称报告作为模型状态证据的效度
- 审计上游实验仓库的实现与结论

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **An independent methodological peer review of terrafying/ai-torture-chamber.**
> L18: The completed study consists of an exploratory factorial pilot, a reproduction
> L99: The study uses a text-only Qwen3-4B instance without a simulated body or

## 星数曲线

```mermaid
xychart-beta
    title "LynnColeArt/ai-hotbox 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-12-26 52 → 2026-12-28 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8d84996725b3` · [字段定义](../../DATASET.md)*
