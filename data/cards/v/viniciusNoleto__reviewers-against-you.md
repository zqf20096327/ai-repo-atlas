# viniciusNoleto/reviewers-against-you

⭐ 3 · MIT · 推送 2026-11-24 · [GitHub](https://github.com/viniciusNoleto/reviewers-against-you) · 个人维护

**投稿前的对抗式同行评审 Claude Code 插件**

以 Claude Code 插件形式运行：将手稿交给由方法学家、统计学家、学者、可重复性审查者组成的评审团，外加魔鬼代言人与主持的编辑。流程含手稿简报、四位评审并行独立评审（其中 Scholar 联网核查引用文献真实性）、辩论会与最终决定（Accept 至 Reject 五档）及 P0–P3 修改路线图。支持期刊/会议标准匹配、standard/adversarial/strict 三种模式、offline 与 quick 模式，输出写入带日期的目录，可用 rebuttal 追加一轮讨论。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四位评审各在独立 subagent 中并行评审，互不可见
- Scholar 联网核查引用文献是否存在、被撤稿及是否支撑引用主张
- 魔鬼代言人同时攻击论文主张与其他评审的批评，编辑逐一裁决
- 支持 CONSORT/STROBE/PRISMA 等报告规范与期刊标准匹配

## 适用场景

- 论文投稿前获得多维度评审意见与决定
- 检查手稿引用文献的真实性与支撑性
- 按目标期刊的报告规范核对手稿

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: A Claude Code plugin that puts your manuscript in front of a hostile but fair editorial board **before** you submit 
> L25: 4. **Decision.** Only the criticisms that survived count: dimension scores, overall score, decision (Accept / Minor
> L45: - **quick**: no subagents; the main session writes the four reviews itself. Cheapest option.

## 星数曲线

```mermaid
xychart-beta
    title "viniciusNoleto/reviewers-against-you 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8c8f1d884537` · [字段定义](../../DATASET.md)*
