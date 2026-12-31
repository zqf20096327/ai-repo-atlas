# velo4705/awesome-free-byok-models

⭐ 113 · Python · CC0-1.0 · 推送 2026-12-30 · [GitHub](https://github.com/velo4705/awesome-free-byok-models) · 个人维护

**面向开发者的免信用卡免费 LLM API 供应商清单**

收录当前提供可自动补充免费额度、注册无需信用卡的文本生成 LLM API 的供应商清单，按额度补充周期（日/周/月）组织，共编目 37 家供应商。每家供应商给出免费额度、Base URL、核验日期及经 `scripts/verify.py` 实测的模型清单（上下文长度、适用场景、首 token 延迟），并标注工具调用、Schema、错误处理等兼容性。收录范围明确排除图像生成、试用后付费及逆向访问渠道，设有移除政策应对免费额度变动。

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

- 37 家免信用卡、额度可自动补充的 API 供应商编目
- 经 scripts/verify.py 实测的配额、上下文与延迟数据及核验日期
- 每家供应商标注工具调用/Schema/错误处理兼容性与 Base URL
- 明确的收录范围与移除政策以应对免费额度变动

## 适用场景

- 为编码工具或自建项目挑选免信用卡的免费 LLM API
- 免费额度触顶时从清单中快速切换备用供应商
- 构建应用前核对各供应商当前配额与延迟数据

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Text‑generation LLM API models that are currently available as free and self‑replenishing from their API providers, 
> L19: **Scope:** Text-generation LLM API models with a *currently available, self-replenishing free tier* -- without requ
> L45: Filtered for coding and general chat capability across 37 Replenishable providers.

## 星数曲线

```mermaid
xychart-beta
    title "velo4705/awesome-free-byok-models 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 94 --> 114
    line [95, 96, 98, 99, 100, 101, 104, 105, 106, 107, 109, 110, 111, 113, 113]
```

2026-12-02 95 → 2026-12-31 113（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `080891343263` · [字段定义](../../DATASET.md)*
