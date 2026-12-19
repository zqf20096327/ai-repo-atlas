# lifeidle/qwen4-flash-air-forecast

⭐ 45 · Python · 推送 2026-12-12 · [GitHub](https://github.com/lifeidle/qwen4-flash-air-forecast) · [官网](https://lifeidle.github.io/qwen4-flash-air-forecast/) · 个人维护 · 中文 README

**追踪 Qwen4 Flash 发布线索与本地部署实测的观测账本**

面向关注 Qwen4 高吞吐档位模型发布动态的本地部署者：聚合官方公告、GitHub PR、榜单等公开线索，按时间倒序追踪 Qwen4 Flash 的 model ID、权重与规格进展，维护证据分级、家族线路图、规格预期与显存账本；附 RTX 5090 上 Qwen3.8-Flash-Next 的量化实测档案（IQ1_S 速率、专家常驻显存、锁页内存）。当前处于观察期，权重未发布，不对未发布型号做确定性承诺。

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

- 按时间倒序聚合 Qwen4 Flash 发布线索并标注证据等级
- RTX 5090 Laptop 24GB 上 Qwen3.8-Flash-Next 实测档案保留
- 显存账本与四档家族线路图梳理 Flash 档位位置
- 列出 5 个观测源与避坑提示

## 适用场景

- 跟踪 Qwen4 Flash 权重与 model ID 何时上线
- 评估 24GB 显存能否跑通下一代 Flash 档量化模型
- 查阅 Qwen3.8-Flash-Next 在 5090 上的历史实测数据

## 场景标签

 · 领域:本地 LLM 部署/信息聚合

## 证据(README 行号)

> L3: > 追踪 **Qwen4 Flash**（Qwen3.8-Flash-Next 的正代后继）的最新公开线索与预期表现 · 权重 / API 上线后切换为实测
> L54: 上代 Qwen3.8-Flash-Next 已在 **RTX 5090 Laptop 24GB + 63.4GB RAM** 上实测跑通：IQ1_S 双路每路 104.8 tok/s，专家常驻显存 15.9 GiB、锁页内存 15
> L87: > **免责声明**：聚合公开信息，不对未发布型号做确定性承诺。所有「预期」均标注证据等级；官方发布前请勿据此采购硬件。

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/qwen4-flash-air-forecast 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 41 --> 46
    line [42, 43, 45, 45]
```

2026-12-14 42 → 2026-12-19 45（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `515f0924c14d` · [字段定义](../../DATASET.md)*
