# dayuwang401/VidRouteBench

⭐ 302 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/dayuwang401/VidRouteBench) · [官网](https://arxiv.org/abs/2611.28099) · 个人维护

**预算约束下文生视频模型路由的公开评测基准**

面向固定预算视频生成服务的路由决策基准：在 16 个模型×配置 arm（成本跨度 121 倍）的统一面板上，度量三项决策——选择调用哪个配置、抽取多少片段、首片段评审分是否触发变更计划。提供五条独立排行榜赛道（单抽/多抽/反馈/预算/I2V）、20 万+条片段标签数据、Qwen3 与 SigLIP2 提示嵌入、SeqPolicy 提交接口与多组基线结果；测试集标签加密保留。评测回放无需 GPU。代码 Apache-2.0，数据许可另见 SOURCES.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五条独立排行榜赛道，分赛道排名且不定义聚合分
- 数据资产含 2,029 条提示、100,275 条片段标签与 12 维评分
- SeqPolicy 统一提交接口，支持单抽与序列决策方法
- 评测基于 32 个固定随机排列的回放比较

## 适用场景

- 在固定预算下为文生视频服务评估路由策略
- 提交 SeqPolicy 策略与 HG-EI 等基线对比得分
- 研究种子噪声与评审分对齐对反馈式路由的影响

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **VidRouteBench** is a public benchmark for budgeted video-generation routing. A video service with a fixed budget m
> L23: |`data/gen/prompts.csv`|2,029 prompts: `prompt_id, split (train 1,220 / dev 405 / test 404), text, source, group`|
> L34: |`data/test/test.csv.enc`|404 test prompts (encrypted; labels withheld)|

## 星数曲线

```mermaid
xychart-beta
    title "dayuwang401/VidRouteBench 星数(近 14 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-30"]
    y-axis "stars" 117 --> 318
    line [133, 181, 247, 254, 267, 274, 276, 284, 296, 298, 299, 301, 302, 302]
```

2026-12-01 133 → 2026-12-30 302（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ab79cb7a1123` · [字段定义](../../DATASET.md)*
