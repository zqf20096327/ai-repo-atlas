# velo4705/awesome-free-byok-models

⭐ 92 · Python · CC0-1.0 · 推送 2026-11-28 · [GitHub](https://github.com/velo4705/awesome-free-byok-models) · 个人维护

**面向开发者的免信用卡免费 LLM API 供应商清单**

以 BYOK（自带密钥）方式收录提供可自动补充免费额度的文本生成 LLM API 供应商。每个条目列出免费额度、Base URL、上下文长度、时延与工具调用等能力核对表，并标注验证日期；数据来自供应商文档及 scripts/verify.py 的 API 实测。收录范围明确排除图像生成、试用后付费、逆向访问等情形，并设有移除策略。清单面向开发者，提示需自行核实各供应商配额与服务条款。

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

- 按配额、上下文、时延表格化展示 40 家可补充免费额度的供应商
- 每个供应商附 Base URL、免费额度、能力核对表与验证日期
- 配额与时延数据经 scripts/verify.py API 实测并标注验证日期
- 明确收录范围与移除策略（付费墙、停止补充、强制验证即移除）

## 适用场景

- 为编程工具或自定义项目寻找免绑卡的免费 LLM API
- 某家免费额度用尽时从清单中切换备用供应商
- 选型时对比各供应商的配额、上下文长度与时延

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Text‑generation LLM API models that are currently available as free and self‑replenishing from their API providers, 
> L19: **Scope:** Text-generation LLM API models with a *currently available, self-replenishing free tier* -- without requ
> L31: Providers offering the strongest verified free tiers across different trade-offs, tabulated based on quota, context

## 星数曲线

```mermaid
xychart-beta
    title "velo4705/awesome-free-byok-models 星数(近 17 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 62 --> 94
    line [67, 68, 69, 70, 72, 73, 64, 80, 83, 84, 85, 86, 87, 88, 91, 92, 92]
```

2026-10-27 67 → 2026-11-29 92（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d37173ecd56f` · [字段定义](../../DATASET.md)*
