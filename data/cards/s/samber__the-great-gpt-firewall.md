# samber/the-great-gpt-firewall

⭐ 102 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/samber/the-great-gpt-firewall) · 个人维护

**汇总用 robots.txt 屏蔽 AI 爬虫的网站清单，按月更新**

一份策展清单：收录使用 robots.txt 限制 AI Agent、AI 爬虫与 GPT 访问的网站，按新闻媒体、流媒体、音乐、社交媒体、学术出版等十余个类别组织，逐月扫描并标注通过/屏蔽/未知状态及占比。附 GPTBot 等 user-agent 的 robots.txt 规则示例与 Python 扫描脚本，可复现生成清单。声明仅供信息参考，征集补充网站、中文网站与新类别。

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

- 按类别整理网站的 AI 爬虫屏蔽状态表并给出统计百分比
- 提供 GPTBot 等 user-agent 的 robots.txt 规则示例
- 提供 Python 扫描脚本（scrape.py）用于复现更新清单
- 每月更新，开放 issue 征集贡献

## 适用场景

- 查询某网站是否屏蔽了 GPTBot 等 AI 爬虫
- 为网站编写 robots.txt 屏蔽 AI 爬虫时参考现有规则
- 研究各类内容网站对 AI 爬虫的屏蔽比例

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: This collection is a curated list of websites that employ the `robots.txt` file to restrict access to AI Agents, AI 
> L5: It will be updated monthly.
> L22: Please note that this blocklist is intended for informational purposes only. Despite the provoking project name, it

## 星数曲线

```mermaid
xychart-beta
    title "samber/the-great-gpt-firewall 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-12", "2026-11-20", "2026-12-05", "2026-12-06"]
    y-axis "stars" 100 --> 103
    line [101, 102, 101, 102, 102]
```

2026-11-06 101 → 2026-12-06 102（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `3c18e53390d7` · [字段定义](../../DATASET.md)*
