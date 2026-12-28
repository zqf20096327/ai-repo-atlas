# velo4705/awesome-free-byok-models

⭐ 111 · Python · CC0-1.0 · 推送 2026-12-27 · [GitHub](https://github.com/velo4705/awesome-free-byok-models) · 个人维护

**面向开发者的免信用卡免费 LLM API 供应商清单（BYOK）**

Awesome 格式的策展清单，收录当前提供自助补充免费额度、注册不需信用卡的文本生成 LLM API 供应商，按额度、上下文长度和延迟制表，并经 scripts/verify.py 实测验证后标注验证日期。收录标准为 OpenAI 兼容或供应商原生端点、额度自动重置；免费层被付费墙化或端点弃用的供应商会被移除。清单面向开发者，供其在编码工具、自建项目和 AI 应用中填入免费 API key 使用，不涉及安装运行本产品本身。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 39 家自助补充免费额度的 API 供应商及各家的免费模型明细
- 以 scripts/verify.py 做实测验证并标注验证日期
- 按额度、上下文、延迟三维度制表并区分编码/对话/推理用途
- 明确的收录范围与移除政策（付费墙化、端点弃用即移除）

## 适用场景

- 给编码工具填一个免信用卡的免费 LLM API key
- 为自建项目挑选有自动补充额度的免费 API 供应商
- 某家免费额度耗尽后从清单中换用备用供应商

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Text‑generation LLM API models that are currently available as free and self‑replenishing from their API providers, 
> L19: **Scope:** Text-generation LLM API models with a *currently available, self-replenishing free tier* -- without requ
> L23: **Data sources:** Quota, context size, and latency figures are drawn from provider documentation and live API verif

## 星数曲线

```mermaid
xychart-beta
    title "velo4705/awesome-free-byok-models 星数(近 15 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-28"]
    y-axis "stars" 91 --> 112
    line [92, 95, 96, 98, 99, 100, 101, 104, 105, 106, 107, 109, 110, 111, 111]
```

2026-11-29 92 → 2026-12-28 111（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a5432413120f` · [字段定义](../../DATASET.md)*
