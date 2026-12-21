# YunxuanSheng/admitigo-open-data

⭐ 22 · Python · 推送 2026-12-20 · [GitHub](https://github.com/YunxuanSheng/admitigo-open-data) · [官网](https://yunxuansheng.github.io/admitigo-open-data/) · 个人维护 · 中文 README

**留学研究生项目开放数据集（12,624 个）+ 零依赖查询巡检工具**

开放数据仓库：收录 12,624 个研究生项目（242 所院校、14 个国家地区），其中 2,384 个附从官网提取的申请截止日期、托福/雅思最低分与 GRE/GMAT 政策，原始文本与解析值并列发布；附标准库实现的 Python 工具做查询解析、schema 巡检、diff 与链接复检，链接检查结果随数据发布。数据来自闭源的 Admitigo 留学申请工作台与 Chrome 填表插件，产品源码不在本仓库分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12,624 个项目、242 所院校、14 个国家地区的结构化 CSV 数据
- 零依赖 Python 工具：查询、schema/重复项巡检、版本 diff
- 全量链接抓取结果（link-check.json）随数据公开
- raw 文本与解析值并列，展示提取结果来源

## 适用场景

- 申请前按国家和专业筛选项目截止日期与语言成绩要求
- 下载后自行维护、补充学校数据并用巡检工具校验
- 搭建留学信息类应用时作为结构化数据源

## 场景标签

 · 领域:教育/留学数据

## 证据(README 行号)

> L3: **Graduate program dataset with deadlines, English test minimums and GRE policy, plus a zero-dependency toolkit to q
> L12: |**Dataset**|12,624 graduate programs · 242 institutions · 14 countries and regions; 2,384 with extracted requireme
> L13: |**Toolkit**|query and parse (`admitigo_data.py`), audit and diff (`data_audit.py`), link re-check (`verify_links.p

## 星数曲线

```mermaid
xychart-beta
    title "YunxuanSheng/admitigo-open-data 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-21"]
    y-axis "stars" 14 --> 23
    line [15, 22, 22]
```

2026-12-16 15 → 2026-12-21 22（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `234550e427a3` · [字段定义](../../DATASET.md)*
