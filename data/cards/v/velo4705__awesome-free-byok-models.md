# velo4705/awesome-free-byok-models

⭐ 111 · Python · CC0-1.0 · 推送 2026-12-26 · [GitHub](https://github.com/velo4705/awesome-free-byok-models) · 个人维护

**无需信用卡即可使用的免费 LLM API 提供商与模型清单**

一份收录带自 replenish 免费额度的文本生成 LLM API 提供商的 awesome 清单，面向开发者。每个条目记录免费额度、上下文长度、工具调用/Schema 支持、Base URL 与验证日期，数据来自提供商文档及仓库自带的 scripts/verify.py 实测（首 token 延迟）。收录范围明确排除图像生成、试用后付费、需身份证或信用卡验证、逆向接口及需实名的大陆网关，并设有移除政策：免费层收费、端点弃用或额度不再自动补充即移除。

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

- 按额度、上下文、延迟实测表格化整理 39 个免费提供商
- 每个提供商标注工具调用/Schema/错误处理支持与验证日期
- 自带 scripts/verify.py 做线上 API 核验
- 明确的收录范围与移除政策

## 适用场景

- 找不需要绑定信用卡的免费 LLM API 接入自己的项目
- 为编码工具挑选免费额度的模型与提供商
- 免费层触发限流时从清单中切换备用提供商

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Text‑generation LLM API models that are currently available as free and self‑replenishing from their API providers, 
> L19: **Scope:** Text-generation LLM API models with a *currently available, self-replenishing free tier* -- without requ

## 星数曲线

```mermaid
xychart-beta
    title "velo4705/awesome-free-byok-models 星数(近 15 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-27"]
    y-axis "stars" 91 --> 112
    line [92, 95, 96, 98, 99, 100, 101, 104, 105, 106, 107, 109, 110, 111, 111]
```

2026-11-28 92 → 2026-12-27 111（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `df4e59aefc65` · [字段定义](../../DATASET.md)*
