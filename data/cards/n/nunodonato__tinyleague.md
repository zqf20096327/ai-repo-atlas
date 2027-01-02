# nunodonato/tinyleague

⭐ 13 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nunodonato/tinyleague) · [官网](https://tinyleague.org) · 个人维护

**近期小型开源权重模型的基准测试分数知识库**

以结构化 JSON 数据加静态站点形式收录近期开源权重模型（1.5B–285B 参数）的基准分数，规定只收官方权重、排除量化重上传，每个分数附来源与来源 URL，分三级来源优先级（HF 模型卡/技术报告为主），来源冲突时保留主值并记录进 conflicts 字段。数据经 schema 校验脚本检查，输出目录可原样部署为含排行榜、分数矩阵与对比页的静态站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分数逐条携带 source 与 source_url，采用三级来源优先级
- 冲突不静默覆盖：保留主值并记录 conflicts 列表
- schema 由 validate.py 强制校验（含范围/年龄/官方性）
- 115 个基准按领域分组，各带独立排行榜与对比页

## 适用场景

- 查找某款小型开源模型在各基准上的官方分数
- 并排对比最多五个模型的基准表现
- 为榜单或报告引用带出处的分数数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A knowledge base of **benchmark scores for recent open-weight AI models**, built to
> L9: ## Criteria (pinned in `data/meta.json`)
> L30: ## Data model

## 星数曲线

```mermaid
xychart-beta
    title "nunodonato/tinyleague 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 14
    line [3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 13]
```

2026-12-04 3 → 2027-01-02 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `d368ac671dca` · [字段定义](../../DATASET.md)*
