# Tencent-Hunyuan/ExplorationBench

⭐ 28 · Python · NOASSERTION · 推送 2026-10-28 · [GitHub](https://github.com/Tencent-Hunyuan/ExplorationBench) · [官网](www.explorationbench.com) · 组织维护 · 中文 README

**评测 AI 系统在可验证异星环境中探索能力的基准**

腾讯混元团队发布的基准，测量 AI 系统在规则可执行验证、且与已知知识冲突的“异星世界”中主动探索的能力。协议为：系统从有缺陷的手册与固定示例出发，四轮内通过单一工具探测环境并获得确定性反馈，每轮由禁用工具的副本报告其归纳的规则并三次作答保留任务。含两个评测世界（AlienCode 程序合成、AlienLogic 形式证明，评测世界不公开需联系代跑）、两个公开 demo 世界、评测代码、解释器与证明检查器，无 LLM 评审。Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个可验证沙盒：AlienCode（隐藏语义的小型计算语言）与 AlienLogic（24 条修补推理规则的自然演绎）
- 评分全部由解释器或证明检查器给出，不使用 LLM 评审
- 提供评测代码、规则包外置的解释器与证明检查器、两个公开 demo 世界
- 通过 OpenRouter 兼容端点接入任意 chat-completions 模型

## 适用场景

- 评估模型在无先验知识环境下自主探索与归纳规则的能力
- 复现论文中 demo 世界的评测流程与结果分析
- 将自家模型提交给官方在私有评测世界上按同一协议打分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L38: Scientific discovery begins where known problems end. There, AI systems must explore: frame hypotheses, design expe
> L100: A world whose rules are public measures recall instead of exploration, so the rules and test instances of the two 
> L157: The two evaluation worlds are not public. To protect the data, we do not currently provide their full contents to 

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/ExplorationBench 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-25 28 → 2026-12-24 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `27c7b1170f70` · [字段定义](../../DATASET.md)*
