# velo4705/awesome-free-byok-models

⭐ 100 · Python · CC0-1.0 · 推送 2026-12-06 · [GitHub](https://github.com/velo4705/awesome-free-byok-models) · 个人维护

**免费 LLM API 提供商策展清单：按额度/延迟/上下文整理免费层**

收录提供可自动补充免费额度、注册无需信用卡的文本生成 LLM API 提供商的策展清单。每条条目记录免费配额（RPM/TPD/月度额度）、Base URL、上下文长度、首 token 延迟与工具调用/Schema/错误处理能力标记，并标注核验日期。数据来自提供商文档与 scripts/verify.py 的实时 API 核验。范围明确排除图像生成、试用后付费、逆向访问等情形，并设定免费层失效即移除的策略。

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

- 收录 41 个可自动补充免费额度的 API 提供商
- 每条记录配额、Base URL、上下文、延迟并标注核验日期
- scripts/verify.py 实时核验免费层可用性
- 明确的收录范围与移除策略（免费层付费化即移除）

## 适用场景

- 为编码工具或自建项目挑选免费 LLM API 提供商
- 某提供商限流后快速找到备选免费层
- 按配额、上下文长度与延迟对比各提供商免费额度

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Text‑generation LLM API models that are currently available as free and self‑replenishing from their API providers, 
> L19: **Scope:** Text-generation LLM API models with a *currently available, self-replenishing free tier* -- without requ
> L45: Filtered for coding and general chat capability across 41 Replenishable providers.

## 星数曲线

```mermaid
xychart-beta
    title "velo4705/awesome-free-byok-models 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 61 --> 103
    line [64, 80, 83, 84, 85, 86, 87, 88, 91, 92, 95, 96, 98, 99, 100, 100]
```

2026-11-07 64 → 2026-12-07 100（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e75d91893c69` · [字段定义](../../DATASET.md)*
