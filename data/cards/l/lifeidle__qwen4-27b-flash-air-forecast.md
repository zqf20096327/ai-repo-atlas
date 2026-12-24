# lifeidle/qwen4-27b-flash-air-forecast

⭐ 49 · Python · 推送 2026-12-24 · [GitHub](https://github.com/lifeidle/qwen4-27b-flash-air-forecast) · [官网](https://lifeidle.github.io/qwen4-27b-flash-air-forecast/) · 个人维护 · 中文 README

**追踪未发布 Qwen4-27B/Flash/Air 传闻与本地部署数据的情报页**

面向关注 Qwen4 未发布型号的本地部署用户，聚合公开渠道的发布线索、预期规格与本地部署记录。核心机制为证据分级（🟢一手 / 🟡线索 / 🔴传闻 / ⚫空白），对未发布型号不做数值外推；收录同档位开源对位模型（Muse Glimmer 1.5-30B、Mistral 5 Nano 95B）作为本地参照，并给出 Hugging Face、ModelScope 等监控来源清单。标注权重发布后将切换为实测数据；README 提示勿据预期做硬件采购决策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对传闻按🟢/🟡/🔴/⚫四级标注证据等级
- 按时间线记录 Qwen4 各档位发布进展与官方空白项
- 提供 27B/Flash 槽位的开源对位模型及其量化、显存数据
- 列出 5 个监控来源（HF/ModelScope/Model Studio/Qwen Code/博客）

## 适用场景

- 等 Qwen4 Flash 权重发布前先看开源对位模型跑本地推理
- 跟踪 Qwen4 未发布档位的一手证据与传闻
- 评估现有 24GB 显卡部署同档模型的显存需求

## 场景标签

 · 领域:LLM 生态/信息聚合

## 证据(README 行号)

> L3: > Tracking the latest public leads on the unreleased **Qwen4-27B / Flash / Air** tiers · switches to measured result
> L14: > Both repos' `archive/` trees are preserved: Flash / Air at the repo root, 27B under `qwen4-27b/archive/`. Evidenc
> L103: ## 🎯 Watch sources (real IDs and weights only appear here)

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/qwen4-27b-flash-air-forecast 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-12-20 46 → 2026-12-24 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c22aaa05907d` · [字段定义](../../DATASET.md)*
