# Ayanlin1688/muse-Tiktok-Skill

⭐ 83 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Ayanlin1688/muse-Tiktok-Skill) · 个人维护 · 中文 README

**电商卖家用的带货视频提示词 Skill，双平台合规**

面向电商带货从业者的开源提示词 Skill：输入产品图、Listing 信息与一句话需求，输出可直接粘贴给 Muse Video 2.0 的带货视频提示词，只产提示词不生成视频。机制包括双锁一致性契约、Listing Spec Lock、比例换算与形态因子锁、抖音平台规则+中国法律双层合规锁、普通话/方言真人化口播写法，并提供 Python 校验脚本在交付前拦截硬错误。限制：仅适配 Muse Video 2.0 家族与旧版 muse 模型，不保证成片无违规，需画后复测与人工审核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输出美区英文版 + 抖音中文版双平台独立提示词
- 确定性 Python 校验脚本拦截尺寸/参数/合规硬错误
- 抖音平台规则 + 广告法等六部法规双层合规约束
- 普通话 + 川渝/东北/粤语等方言真人化口播写法

## 适用场景

- 为 TikTok Shop 美区商品写规避 Product Mismatch 扣分的视频提示词
- 给抖音电商产品生成带广告法合规检查的带货口播
- 按品类复用同一套 Skill 产出不同形态商品的提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7:  把「产品图 + Listing + 一句话需求」变成可直接粘贴的提示词；只产提示词，不生成视频。
> L27: > **本 Skill 只产提示词。** 生成、剪辑、拼接、配音由你自己的工具完成。

## 星数曲线

```mermaid
xychart-beta
    title "Ayanlin1688/muse-Tiktok-Skill 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 76 --> 84
    line [77, 78, 83]
```

2026-12-30 77 → 2027-01-01 83（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9ff2ca935a87` · [字段定义](../../DATASET.md)*
