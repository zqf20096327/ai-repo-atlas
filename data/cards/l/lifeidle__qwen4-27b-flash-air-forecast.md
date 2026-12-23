# lifeidle/qwen4-27b-flash-air-forecast

⭐ 48 · Python · 推送 2026-12-22 · [GitHub](https://github.com/lifeidle/qwen4-27b-flash-air-forecast) · [官网](https://lifeidle.github.io/qwen4-27b-flash-air-forecast/) · 个人维护 · 中文 README

**Qwen4 未发布档位的发布线索追踪与本地部署台账（双语）**

追踪未发布的 Qwen4-27B / Flash / Air 三个档位公开线索的观察型仓库：以信息时间线组织新闻，按🟢第一方/🟡线索/🔴传闻/⚫空白四级标注证据，不为未发布档位做数值外推；聚合 HF、ModelScope、Model Studio 等来源的模型 ID 与权重上线状态，并维护本地部署台账与同档开源对标模型（Muse Glimmer 1.5-30B / Mistral 5 Nano 95B）的量化与显存数据。权重落地后切换为实测结果。提供 GitHub Pages 站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 证据分级体系（第一方/线索/传闻/空白），不做数值外推
- 盯源清单：HF、ModelScope、Model Studio、Qwen Code 等 5 个来源
- 同档开源对标模型的量化×显存×引擎数据（peers 页）
- 历史 5090 实测基准存档与权重落地后重算计划

## 适用场景

- 等待 Qwen4 Flash/27B 开源时跟踪权重上线动态
- 为 24GB 显卡查找同档可本地运行的开源替代模型
- 查阅低激活 MoE 模型的本地量化部署数据

## 场景标签

 · 领域:LLM 生态/信息追踪

## 证据(README 行号)

> L3: > Tracking the latest public leads on the unreleased **Qwen4-27B / Flash / Air** tiers · switches to measured result
> L14: > Both repos' `archive/` trees are preserved: Flash / Air at the repo root, 27B under `qwen4-27b/archive/`. Evidenc
> L25: > Want a runnable stand-in while waiting? See "Open-model peers" below (Muse Glimmer 1.5-30B / Mistral 5 Nano 95B).

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/qwen4-27b-flash-air-forecast 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48]
```

2026-12-20 46 → 2026-12-23 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c2f0acdd42b8` · [字段定义](../../DATASET.md)*
