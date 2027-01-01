# nelionel/no-person-think-same

⭐ 6 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/nelionel/no-person-think-same) · 个人维护

**LLM 语义传送基准：33 词限制下跨开发者模型传密并评测**

一个记录型评测项目：一个模型拿到秘密与 33 个允许词表写出消息，另一开发者的模型在无示例、无共享密钥、无反馈条件下读消息并猜出秘密，裁判按 0-3 打分。仓库提供 67,000+ 局对局数据、按月评估脚本、PELO 模型评分（Encoder/Decoder ELO 均值）、审计与已知局限说明，附可对猜的网站（用自有 API key）。重算数值需 Python 3.11+ 与 numpy/scipy，无需网络与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28,469+38,878 局对局数据及逐列字典全部公开
- PELO 评分：30 个模型的 Encoder/Decoder ELO 统一口径
- tools/check_all.py 可从数据重算全部声明数值
- 自带红队审计与 KNOWN_ISSUES 局限说明页

## 适用场景

- 研究跨模型/跨开发者语义传递能力
- 复算并审计评测数据的每一项声明
- 在网站上亲自猜秘密或为模型写受限词消息

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: One language model gets a secret and a list of 33 allowed words. It writes a message. A model from a
> L7: How the game works: one model writes a message in a restricted vocabulary, other models read it alone and guess, a j
> L19: 1. **It works between developers.** On a grid of 28 models from five developers, a reader from another

## 星数曲线

```mermaid
xychart-beta
    title "nelionel/no-person-think-same 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-27", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-13 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `79aecc16ee2b` · [字段定义](../../DATASET.md)*
