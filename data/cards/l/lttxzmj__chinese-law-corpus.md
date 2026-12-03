# lttxzmj/chinese-law-corpus

⭐ 45 · NOASSERTION · 推送 2026-11-17 · [GitHub](https://github.com/lttxzmj/chinese-law-corpus) · [官网](https://gitee.com/chengzi_h/chinese-law-corpus) · 个人维护 · 中文 README

**中国法律法规与案例结构化 JSON 语料库，供 RAG/NLP 使用**

结构化的中国法律语料：1513 部现行法律、司法解释与行政法规（56,182 条逐条 JSON，带效力状态、公布/施行日期与官方来源）、278 件最高法指导性案例与 445 件公报案例文书，整理与结构化部分以 CC0 释出。仓库已整体迁移至 Gitee 并持续更新，推荐匿名 git clone 获取全量数据（约 67MB），提供稳定法条 ID 便于引用与检索基准。声明为非官方整理，正式引用以官方数据库为准。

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

- 1513 部法律/司法解释/行政法规，56,182 条逐条结构化 JSON
- 278 件最高法指导性案例 + 445 件公报案例文书
- 稳定法条 ID（如 civil-code-0577）支持引用核验
- CC0 释出，可自由使用（含商用）

## 适用场景

- 为中文法律问答系统构建 RAG 检索语料
- 做法律文本检索与引用基准评测
- 核验 AI 生成内容的法条引用是否有出处

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # 中国法律法规与案例结构化语料库
> L3: > Structured corpus of Chinese laws, regulations, judicial interpretations and court cases in clean JSON.
> L11: 内容与口径不变：**1513 部现行法律、司法解释与行政法规（56,182 条逐条结构化，带效力状态、公布/施行日期与官方来源）+ 278 件最高人民法院指导性案例 + 445 件《最高人民法院公报》案例文书**，整理与结构化部分

## 星数曲线

```mermaid
xychart-beta
    title "lttxzmj/chinese-law-corpus 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-26", "2026-12-03"]
    y-axis "stars" 31 --> 46
    line [38, 39, 32, 42, 43, 44, 45, 45]
```

2026-10-31 38 → 2026-12-03 45（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `f5b58a9d744d` · [字段定义](../../DATASET.md)*
