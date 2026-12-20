# Anil-matcha/awesome-uncensored-llms

⭐ 22 · NOASSERTION · 推送 2026-11-24 · [GitHub](https://github.com/Anil-matcha/awesome-uncensored-llms) · 个人维护

**低拒答/去审查 LLM 模型的溯源编目清单**

一份带来源追踪的模型目录：收录低拒答、abliterated 及社区报告的开放权重与托管语言模型，分为托管变体/社区报告候选与开放权重 checkpoint 两类，并用五级状态（Verified low-refusal 至 To verify）标注证据程度。README 明确声明 uncensored 非标准化技术属性，条目区分模型权重与运行其的服务接口；附带选型表、来源核查注意事项与一个五步评估流程。维护者另有图像、视频、编码模型等配套清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五级证据状态区分已复现、社区报告与待验证条目
- 区分模型权重与其托管服务/接口的来源追踪
- 包含托管端点别名表（含 Muapi 端点 slug）
- 提供五步模型评估计划模板

## 适用场景

- 评估选型低拒答或 abliterated 模型时核对来源与许可
- 将修改后模型与其基座模型在相同设置下对比
- 研究模型拒绝行为并设计可复现的评估流程
- 寻找可本地离线运行的开放权重 checkpoint

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: > A source-tracked guide to open-weight, low-refusal, abliterated, and community-reported hosted language models. En
> L25: This is a shortlist for evaluation, not a benchmark ranking. The first group includes recent hosted model names and
> L29: |Verified low-refusal|A maintainer reproduced the result on the exact version and recorded the setup.|

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/awesome-uncensored-llms 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-04", "2026-12-06", "2026-12-14", "2026-12-20"]
    y-axis "stars" 17 --> 23
    line [18, 19, 20, 21, 22, 22]
```

2026-11-21 18 → 2026-12-20 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cfe4101e173e` · [字段定义](../../DATASET.md)*
