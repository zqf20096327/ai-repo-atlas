# samber/the-great-gpt-firewall

⭐ 102 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/samber/the-great-gpt-firewall) · 个人维护

**robots.txt 限制 AI 爬虫/GPT 的网站策展清单**

收录使用 robots.txt 限制 AI Agent、AI 爬虫与 GPT 访问的网站清单，按新闻、流媒体、音乐、社交、学术、开发等约 12 个类别组织，每类给出扫描数量与放行/封锁/未知比例，并逐站标注国家与状态。清单每月更新（最新为 2027-01 批次）。提供 scrape.py 抓取脚本（Python venv + pip 安装依赖后运行）用于生成数据，README 声明仅为信息用途。面向需要了解各站点 AI 爬虫封锁策略的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 12 个类别、200+ 网站的封锁状态表（Passing/Blocked/Unknown 比例统计）
- 每月更新的扫描批次（含 2027-01 更新）
- 附 scrape.py 抓取脚本，Python 环境可自行构建数据
- 含 OpenAI GPTBot 等 robots.txt 规则示例

## 适用场景

- 查询某新闻或内容网站是否屏蔽 AI 爬虫
- 研究各行业对 AI 抓取的 robots.txt 策略分布
- 为网站配置自己的 AI 爬虫封锁规则做参考

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: This collection is a curated list of websites that employ the `robots.txt` file to restrict access to AI Agents, AI 
> L5: It will be updated monthly.
> L24: ## 2027-01 update

## 星数曲线

```mermaid
xychart-beta
    title "samber/the-great-gpt-firewall 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2027-01-02"]
    y-axis "stars" 100 --> 103
    line [101, 102, 102]
```

2026-12-04 101 → 2027-01-02 102（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `aa3d3510625d` · [字段定义](../../DATASET.md)*
