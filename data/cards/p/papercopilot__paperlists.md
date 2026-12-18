# papercopilot/paperlists

⭐ 978 · Python · 推送 2026-12-17 · [GitHub](https://github.com/papercopilot/paperlists) · [官网](https://papercopilot.com/) · 组织维护

**AI 顶会论文清单数据集：下载与本地检索 ICLR/NeurIPS 等论文记录**

Paper Copilot 项目维护的论文清单数据仓库，汇集来自 OpenReview、会议论文集与官方网站的已发表论文记录，按会议与年度组织为 JSON 数组文件，覆盖 ICLR、NeurIPS、ICML、SIGGRAPH、CVPR、EMNLP、CoRL 等。数据托管在 Hugging Face，提供 download.py 下载与校验工具、restore_daily.py 重建 ICLR 2027 每日快照，并附带 Streamlit 网页检索与命令行 extract.py 搜索工具。各年份记录字段与 track 因会议届次而异，数据仅覆盖主办方公开的记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 ICLR/NeurIPS/ICML/SIGGRAPH/CVPR 等多会议多年份 JSON 论文记录
- download.py 支持下载、SHA-256 校验与按版本号/revision 复现历史目录
- 附带 Streamlit 网页检索与命令行 extract.py 关键词搜索工具
- ICLR 2027 每日快照可经 restore_daily.py 重建为论文数组

## 适用场景

- 下载特定年份顶会的论文清单做统计分析
- 本地按关键词/字段检索会议论文
- 获取 ICLR 2027 的每日观测快照数据

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: Paper Copilot brings together published
> L17: Each annual JSON file is an array of paper records. Available fields and

## 星数曲线

```mermaid
xychart-beta
    title "papercopilot/paperlists 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 966 --> 979
    line [967, 968, 969, 970, 971, 972, 973, 974, 975, 976, 977, 978]
```

2026-11-19 967 → 2026-12-18 978（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `298063add959` · [字段定义](../../DATASET.md)*
