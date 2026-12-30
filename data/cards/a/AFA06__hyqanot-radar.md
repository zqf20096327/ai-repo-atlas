# AFA06/hyqanot-radar

⭐ 7 · TypeScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/AFA06/hyqanot-radar) · [官网](https://afa06.github.io/hyqanot-radar/) · 组织维护

**给航空公司收益与网络团队的竞争对手动向监测与决策支持平台**

面向航空公司收益管理与网络分析团队的竞争情报原型：采集竞争对手观察数据后，用确定性规则检测航线变动（新进入者、运力增减、票价下调），按可解释的 0-100 评分排序信号，LLM 仅基于已确认事实撰写四段式商业解读，并用数字守卫校验输出，分析师人工审阅后记录决策。引擎完全离线可用，无 API key 时回退到模板答案；当前在合成数据上运行，未校准真实航司决策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性变动检测与可拆解的 0-100 优先级评分（公式与阈值公开）
- LLM 生成商业简报，代码级数字守卫校验，不符则回退模板
- 无 API key 时全流程可用（模板答案），引擎离线运行
- 决策留痕：每个决策与依据证据一并持久化

## 适用场景

- 每周筛选值得关注的竞争对手航线变动
- 为变动信号生成可审阅的商业解读简报
- 记录分析师对每个信号的接受/拒绝决策及依据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Aviation competitive intelligence and commercial decision support for airline revenue and network teams.**
> L177: - **Engine first.** Detection and scoring are deterministic and work offline. The AI layer is optional;
> L197: The LLM is used for one job: **writing a short commercial interpretation of facts the engine has already

## 星数曲线

```mermaid
xychart-beta
    title "AFA06/hyqanot-radar 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 8
    line [3, 4, 6, 7, 7]
```

2026-12-09 3 → 2026-12-30 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c1de19402b50` · [字段定义](../../DATASET.md)*
