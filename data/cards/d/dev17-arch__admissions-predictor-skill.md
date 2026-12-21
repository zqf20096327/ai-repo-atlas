# dev17-arch/admissions-predictor-skill

⭐ 3 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/dev17-arch/admissions-predictor-skill) · 个人维护

**Claude 技能：为学生预测大学录取概率与选校梯度**

以 Claude Skill 形式提供的大学录取概率评估工具：收集成绩、标化、课外活动等档案，将 IB、A-levels、CBSE、多国课程体系成绩归一化，检索各校最新录取率与中间 50% 分数区间，输出 reach/match/safety 选校梯度、基于 SFFA v. Harvard 公开的 Harvard 1–6 评分标准的阅读人评级，以及缺失要求与短板的差距分析。面向全球申请大学的学生，通过 claude.ai/桌面端加载或 Claude Code 安装；声明录取本身不确定，仅给出概率区间而非精确百分比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多课程体系成绩归一化（IB、A-levels、CBSE/ISC、ATAR、Abitur 等）
- Harvard 1–6 阅读人五维评级与综合评级估算
- reach/match/safety 分层，区分美式 holistic 与英联邦 grade-based 逻辑
- 缺失要求与最高影响修复项的差距分析

## 适用场景

- 让 Claude 评估我的 profile 被目标校录取的机会
- 帮我构建一份有保底校的选校清单
- 检查申请材料还缺哪些要求与提升点

## 场景标签

 · 领域:教育/升学咨询

## 证据(README 行号)

> L1: # 🎓 Admissions Predictor — a Claude Skill
> L7: Give Claude your grades, test scores and activities, and this skill turns it into the calibrated, school-by-school a

## 星数曲线

```mermaid
xychart-beta
    title "dev17-arch/admissions-predictor-skill 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0d653f340522` · [字段定义](../../DATASET.md)*
