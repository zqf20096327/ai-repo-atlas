# 4ditya-sharma/job-radar

⭐ 19 · Python · 推送 2027-01-01 · [GitHub](https://github.com/4ditya-sharma/job-radar) · [官网](https://4ditya-sharma.github.io/job-radar/) · 个人维护

**面向印度学生/应届生的每日更新的科技实习与入门职位清单**

一个每日自动运行的职位雷达：GitHub Actions 上运行的 Python 程序每天早上读取 2 万多家公司的招聘板公共 API（Greenhouse、Lever、Ashby 等）及热门实习清单，筛选面向无工作经验学生的 ML/AI、数据与软件类实习、学徒和入门岗位（印度或可远程），过滤高级岗与收费岗，输出到 radar-data 分支的 JSON，并由静态页面展示过滤与搜索。每条职位按规则标注获录几率标签（🟢/🟠/⚪）。用户可 fork 仓库修改 radar_config.json 定制目标岗位与技能。仅用 Python 标准库，无需服务器。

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

- 每日约 7:45（印度时间）经 GitHub Actions 自动运行，无服务器无登录
- 读取 20,000+ 公司招聘板公共 API（Greenhouse/Lever/Ashby/SmartRecruiters/Recruitee/Workday/Amazon）
- 按发布文本规则给每条职位标注 🟢/🟠/⚪ 三档机会标签
- radar.py 仅用 Python 标准库，支持 fork 后自定义 profile 与批次年份

## 适用场景

- 我作为 2028 届 B.Tech 学生每天找无经验要求的实习
- 我想按自己的技能和目标岗位定制一份私人职位雷达
- 我需要过滤掉要求 2 年以上经验或仅限硕博的岗位

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L15: - **Every morning** (about 7:45 am India time) a small Python program runs free on GitHub Actions. No server, no lo
> L20: - **It saves** the list as `data/jobs.json` on the separate `radar-data` branch (replaced every run, so `main` hold
> L30: The labels come from simple rules on the posting's text, tuned for a B.Tech student graduating in 2028. Always read

## 星数曲线

```mermaid
xychart-beta
    title "4ditya-sharma/job-radar 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 18
    line [11, 12, 13, 14, 15, 16, 15, 16, 17, 17]
```

2026-12-04 11 → 2027-01-02 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `71145f950e04` · [字段定义](../../DATASET.md)*
