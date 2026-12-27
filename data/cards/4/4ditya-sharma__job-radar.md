# 4ditya-sharma/job-radar

⭐ 15 · Python · 推送 2026-12-26 · [GitHub](https://github.com/4ditya-sharma/job-radar) · [官网](https://4ditya-sharma.github.io/job-radar/) · 个人维护

**面向印度/远程应届生的每日技术职位聚合清单**

通过 GitHub Actions 每天早晨运行的 Python 脚本（仅标准库），读取 20,000+ 公司招聘板（Greenhouse、Lever、Ashby、SmartRecruiters、Recruitee、Workday、Amazon）的公开 API 以及多个 GitHub 实习清单，筛选面向无工作经验学生的实习/入门级技术岗位，保存为 jobs.json 并经 GitHub Pages 展示为带过滤与搜索的职位板。每条职位按发布文本的规则标注 🟢/🟠/⚪ 三档机会标签。用户可 fork 后修改 radar_config.json 定制自己的批次、岗位与技能。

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

- 每日定时抓取 20,000+ 公司招聘板 API（Greenhouse/Lever/Ashby 等）
- 针对无经验学生的三档机会标签规则（🟢/🟠/⚪）
- 纯 Python 标准库实现，免服务器免登录，跑在 GitHub Actions
- 支持 fork 后编辑 radar_config.json 自定义岗位画像

## 适用场景

- 查找印度或远程、面向应届生的实习与入门级技术岗位
- fork 后按自己的毕业年份和技能定制职位雷达
- 每天早晨查看自动更新的职位板页面

## 场景标签

`网页抓取` `精选清单` · 领域:效率与自动化

## 证据(README 行号)

> L15: - **Every morning** (about 7:45 am India time) a small Python program runs free on GitHub Actions. No server, no lo
> L30: The labels come from simple rules on the posting's text, tuned for a B.Tech student graduating in 2028. Always read

## 星数曲线

```mermaid
xychart-beta
    title "4ditya-sharma/job-radar 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 8 --> 17
    line [9, 11, 12, 13, 14, 15, 16, 15, 15]
```

2026-11-29 9 → 2026-12-27 15（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1cc763cb3f7d` · [字段定义](../../DATASET.md)*
