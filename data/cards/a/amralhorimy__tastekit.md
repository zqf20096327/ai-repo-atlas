# amralhorimy/tastekit

⭐ 3 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/amralhorimy/tastekit) · 个人维护

**自托管个性化引擎：学习兴趣并经行为反馈持续优化推荐排序**

通过 HTTP 接入任意后端的自托管个性化引擎，回答四类问题：长短期兴趣建模、多来源候选生成（向量检索、共访、热度、上下文、探索）、基于 LightGBM LambdaRank 的上下文感知排序、DPP 多样化与防重复机制。领域以 YAML 适配包切换（含电商/内容/教育示例），支持阿拉伯语与英语。运行依赖 Postgres 17 + pgvector（Redis 可选），多租户、API key、Prometheus 指标，当前版本 v0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 上下文感知排序：LightGBM LambdaRank + DPP 多样化、类别上限、防重复记忆
- 诚实学习闭环：位置偏差校正训练、离线门槛、影子运行、bootstrap 提升判定后上线，一键回滚
- 领域无关：适配包为 YAML（含 ecommerce/content/education），无需改代码
- 每个推荐项返回 reasons，用户画像可通过 profile 接口读取

## 适用场景

- 给电商/内容/教育应用接入个性化推荐与重排序
- 已有搜索系统时仅作为个性化重排序器使用
- 需要可解释推荐理由与用户画像的场景

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L3: **A self-hosted personalization engine you plug into any backend over HTTP.**
> L8: 3. **What are they likely to engage with — *right now*?** — context-aware, learned ranking (LightGBM LambdaRank)

## 星数曲线

```mermaid
xychart-beta
    title "amralhorimy/tastekit 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d6f42e7a0c38` · [字段定义](../../DATASET.md)*
