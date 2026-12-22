# velo4705/awesome-free-byok-models

⭐ 111 · Python · CC0-1.0 · 推送 2026-12-21 · [GitHub](https://github.com/velo4705/awesome-free-byok-models) · 个人维护

**无需信用卡的免费 BYOK LLM API 供应商清单**

以 BYOK 方式整理提供自补充免费额度的文本生成 LLM API：按供应商条目列出免费额度、Base URL、验证日期、每款免费模型的上下文长度、适用用途与首 token 延迟，并用 scripts/verify.py 从供应商文档与实际 API 调用采集数据。收录范围限定注册无需信用卡、额度自动重置、可标准 API 调用的供应商，排除图像生成与逆向接入等情形，并声明免费额度变动时的移除政策。面向开发者，用于接入编程工具或自定义项目。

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

- 39 个 Replenishable 供应商条目，含额度、上下文、延迟与验证日期
- scripts/verify.py 对配额与延迟做实际 API 验证
- 明确的收录范围（Scope）与移除政策
- 推荐供应商按配额、上下文、延迟分档列出

## 适用场景

- 为编程工具挑选无需信用卡的免费 LLM API
- 某家免费额度用尽时找备选供应商
- 接入自定义项目前核对各供应商配额与端点

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Text‑generation LLM API models that are currently available as free and self‑replenishing from their API providers, 
> L19: **Scope:** Text-generation LLM API models with a *currently available, self-replenishing free tier* -- without requ

## 星数曲线

```mermaid
xychart-beta
    title "velo4705/awesome-free-byok-models 星数(近 17 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 86 --> 113
    line [88, 91, 92, 95, 96, 98, 99, 100, 101, 104, 105, 106, 107, 109, 110, 111, 111]
```

2026-11-23 88 → 2026-12-22 111（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `df7c3507e425` · [字段定义](../../DATASET.md)*
