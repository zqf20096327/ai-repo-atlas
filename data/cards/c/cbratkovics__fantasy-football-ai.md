# cbratkovics/fantasy-football-ai

⭐ 17 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/cbratkovics/fantasy-football-ai) · [官网](https://fantasy-football-ai.vercel.app) · 个人维护

**给梦幻橄榄球玩家输出每周 NFL 球员得分预测的 ML 流水线**

从 nflverse 数据生成 QB/RB/WR/TE 每周梦幻得分预测：每个位置一个随机森林模型加 XGBoost 挑战者，65 个严格滞后特征并带泄漏测试，在 2024/2025 两个赛季上与因果滚动均值基线做时间验证；每次评估输出带输入哈希与提交记录的 JSON 工件。GitHub Actions 每周自动重新评分并自主决定发布/暂缓/晋升。服务端为 Hugging Face 上的 FastAPI（Docker 镜像），前端为 Vercel 上的 Next.js，含 Decision Lab 决策记录与回放功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每周自动评分流水线：数据契约→PSI 漂移→评分→影子评估→发布/暂缓/晋升
- 65 个滞后特征的 as-of 特征模块，附带真实数据上的泄漏测试
- 滚动起点折叠评估，全部结果以带哈希的 JSON 工件形式发布
- Decision Lab 提供 start/sit 决策对比、假设调整与可回放凭证

## 适用场景

- 每周获取 QB/RB/WR/TE 的梦幻得分投影作为阵容决策参考
- 在 Decision Lab 中对比多个候选球员并记录决策复盘
- 参考其时序验证与无泄漏评估方法构建体育预测流水线

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L34: Weekly NFL fantasy-point projections for QB / RB / WR / TE, built so that **every number can be
> L37: that cannot see the future, and a GitHub Actions job that re-scores each week and decides on its
> L47:  Weekly job: data contracts → drift (PSI) → score → shadow-evaluate → publish / hold / promote · stateless FastAPI 

## 星数曲线

```mermaid
xychart-beta
    title "cbratkovics/fantasy-football-ai 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-30 17 → 2026-12-29 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b0629c4f9fca` · [字段定义](../../DATASET.md)*
