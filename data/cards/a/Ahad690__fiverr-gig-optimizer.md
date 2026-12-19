# Ahad690/fiverr-gig-optimizer

⭐ 10 · Python · MIT · 推送 2026-07-26 · [GitHub](https://github.com/Ahad690/fiverr-gig-optimizer) · 个人维护

**给 Fiverr 卖家的 Claude Code 技能：生成有据可查的 gig 目录与定价**

以 Claude Code 技能形式发布，把用户的服务清单转为优化后的 Fiverr gig 目录：标题、标签、三档定价、描述、缩略图规格、分阶段上线计划与交叉销售映射。市场类数字（竞争度、需求、竞品价格）不由 LLM 估算，而由确定性 Python 脚本基于可查数据计算，每个分数附来源说明行；数据缺失时向用户询问而非编造。三条数据路径：内置样例数据（标注日期与匹配置信度）、手动粘贴 Fiverr 搜索计数、可选的在线抓取（默认无 API key，可选 Apify 回退）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 竞争/需求/定价由可审计脚本计算，每个分数附 provenance 行
- 三种数据路径：样例数据、手动计数、opt-in 在线抓取
- 评分常量集中在 scoring-config.json，可自行调参
- 数据贡献默认关闭，需 HF_TOKEN 且带 PII 守卫

## 适用场景

- 为自己的 Fiverr 服务生成带三档定价的 gig 目录
- 把现有 Fiverr 主页的 gig 与市场基准对比并重写
- 维护一份随抓取累积增长的本地基准数据集

## 场景标签

 · 领域:自由职业/电商运营工具

## 证据(README 行号)

> L19: A Claude Code skill that turns your list of services into an optimized,
> L32: changes every run. Here, the LLM never produces a market figure. Competition,
> L207: - No machine learning, training, or ranking prediction — scoring is rule-based.

## 星数曲线

```mermaid
xychart-beta
    title "Ahad690/fiverr-gig-optimizer 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-13 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `5db61c97f0f0` · [字段定义](../../DATASET.md)*
