# velo4705/awesome-free-byok-models

⭐ 111 · Python · CC0-1.0 · 推送 2026-12-23 · [GitHub](https://github.com/velo4705/awesome-free-byok-models) · 个人维护

**免信用卡的免费 LLM API 清单，供开发者按 BYOK 接入**

一份策展清单，收录当前提供可自动续期的免费额度、注册无需信用卡的文本生成 LLM API 提供商，按配额、上下文长度与延迟制表，标注各模型是否支持工具调用、Schema 与限流安全。收录范围明确排除图像生成、试用后付费、需实名/信用卡验证及逆向接入的服务，并声明移除策略；数据来自提供商文档与 scripts/verify.py 的实测验证，附验证日期。面向开发者，用于接入编码工具或自建项目。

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

- 按配额、上下文、延迟三维度制表，附提供商免费额度与验证日期
- 声明收录范围与移除策略（免费层付费化/停更/强制验证即移除）
- 附 scripts/verify.py 实测配额与首 token 延迟
- 列出各提供商的免费模型清单及其适用方向（Code/Reasoning/Vision）

## 适用场景

- 为编码工具寻找免信用卡的免费 API 提供商
- 某提供商触发限流时从此清单切换到备选
- 接入自建项目前核对当前免费额度与配额

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Text‑generation LLM API models that are currently available as free and self‑replenishing from their API providers, 
> L19: **Scope:** Text-generation LLM API models with a *currently available, self-replenishing free tier* -- without requ
> L31: Providers offering the strongest verified free tiers across different trade-offs, tabulated based on quota, context

## 星数曲线

```mermaid
xychart-beta
    title "velo4705/awesome-free-byok-models 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 89 --> 113
    line [91, 92, 95, 96, 98, 99, 100, 101, 104, 105, 106, 107, 109, 110, 111, 111]
```

2026-11-25 91 → 2026-12-24 111（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5f26828b9f75` · [字段定义](../../DATASET.md)*
