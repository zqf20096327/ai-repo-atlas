# Ayanlin1688/muse-Tiktok-Skill

⭐ 83 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Ayanlin1688/muse-Tiktok-Skill) · 个人维护 · 中文 README

**给电商卖家把产品图+Listing 变成合规带货视频提示词的 Agent Skill**

一个装进本地 Agent 的开源提示词 Skill：输入产品图、Listing 信息与一句话需求，输出可直接粘贴给 Muse Video 的带货视频提示词，本身不生成视频。核心机制包括 Listing Spec Lock 尺寸比例换算、产品形态因子锁、抖音平台规则与国内法律双层合规锁、普通话与方言真人化口播写法，并附带 Python 校验脚本与成片验收闸门拦截硬错误。限制：仅适配 Muse Video 2.0 家族与旧版 Muse 参数，不保证模型成片无违规。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双平台双版本输出：美区英文提示词 + 抖音中文提示词
- Listing Truth & Evidence Lock 与比例换算校验（误差 >15% 拦截）
- 抖音平台规则 + 广告法等六部法规双层合规约束
- Python 确定性校验脚本与成片交付四项签核闸门

## 适用场景

- 写 TikTok Shop 美区带货视频提示词，规避 Product Mismatch 扣分
- 写抖音电商口播稿，避开极限词与广告法红线
- 用四川话/粤语等方言生成真人化带货口播

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7:  把「产品图 + Listing + 一句话需求」变成可直接粘贴的提示词；只产提示词，不生成视频。
> L27: > **本 Skill 只产提示词。** 生成、剪辑、拼接、配音由你自己的工具完成。
> L34: - 你想要一个 **能装进本地 Agent、带校验脚本、可审计** 的开源 Skill，而不是再收藏一堆零散提示词模板？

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6a62c7d0900f` · [字段定义](../../DATASET.md)*
