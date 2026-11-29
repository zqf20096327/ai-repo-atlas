# Vaquill-AI/open-us-law

⭐ 100 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/Vaquill-AI/open-us-law) · [官网](https://huggingface.co/datasets/vaquill/open-us-law) · 组织维护

**面向研究者的美国一手法律开放数据集，含采集管线**

从政府出版来源自动采集的美国法律结构化语料：成文法、法规、宪法、法院规则等 8 类共 500 万+ 条目，每条保留来源链接，以 Parquet 文件在 Hugging Face 提供下载，并附按联邦/各州分类的抓取器源码。数据为季度快照，遵守 CC BY-NC 4.0；API 面向学生、学术研究者与法律援助免费开放，有速率限制且无可用性保证。数据集本身不含法律建议，条目可能包含已废止法律及页面残留文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 500 万+ 条目覆盖 8 类法律文本，含联邦与 45+ 州
- 每条保留政府出版源链接，法律文本为公有领域
- Parquet 格式分发，附按法律类型组织的抓取器源码
- 非商业用途免费 API，含 1,000 起始额度

## 适用场景

- 下载特定州或类型的成文法用于法律研究
- 用抓取器自行采集政府网站的法律文本
- 为非商业法律援助项目接入免费 API

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: **US law in one free download, collected from government publishers.**
> L13: ## What's inside
> L35: Files are in Parquet, a format for data tools. They don't open in Word or a PDF reader.

## 星数曲线

```mermaid
xychart-beta
    title "Vaquill-AI/open-us-law 星数(近 13 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-29"]
    y-axis "stars" 83 --> 101
    line [86, 87, 88, 90, 91, 84, 94, 95, 96, 97, 98, 100, 100]
```

2026-10-27 86 → 2026-11-29 100（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `080c148a0c87` · [字段定义](../../DATASET.md)*
