# ranajahanzaib/construction-scope-normalizer

⭐ 3 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/ranajahanzaib/construction-scope-normalizer) · 个人维护

**市政施工许可描述归一化与跨城市模型泛化研究工作区**

ScopeAtlas 是一个应用研究工作区：从官方 Socrata 数据源摄取市政施工许可描述，预处理后经规则基线生成弱标签，仅在人工审批标注上训练 TF-IDF/逻辑回归分类器，并按留出城市评估跨城市泛化。保留原始描述与来源元数据，弱标签标记为未经审核。提供 Python CLI/API、FastAPI、Next.js 工作台、Rust 规则服务、Go 网关与 PostgreSQL 模式。仓库不含语料、已训练模型或基准结果，需本地摄取数据。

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

- 配置六个官方 Socrata 数据源，适配器支持分页、重试与确定性 ID 排序
- 仅接受人工审批标注作为训练真值，弱标签不作为 ground truth
- 城市留出划分工具记录被排除的归一化描述重叠
- CPU 可运行的 scikit-learn TF-IDF/逻辑回归基线管线

## 适用场景

- 构建跨城市可比的施工许可描述分类语料
- 评估分类模型在未参与训练城市上的表现
- 组织许可描述的盲审人工标注流程

## 场景标签

`科研工具` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: ScopeAtlas is an applied research workspace for normalizing municipal construction permit descriptions and testing w
> L7: > **Research status:** The repository currently configures six official Socrata sources and provides a working inges
> L57: The baseline is a CPU-capable scikit-learn TF-IDF/logistic regression pipeline. Evaluation fits separately for each

## 星数曲线

```mermaid
xychart-beta
    title "ranajahanzaib/construction-scope-normalizer 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f31b2309265e` · [字段定义](../../DATASET.md)*
