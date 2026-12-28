# Poushali-02/seedreach

⭐ 21 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Poushali-02/seedreach) · [官网](https://seedreach.space) · 个人维护

**为求职者自动起草个性化创业公司冷邮件并存入 Gmail 草稿箱的 CLI**

SeedReach 是一个 Python 命令行工具：从 YC、Hacker News、Product Hunt、融资新闻等来源抓取正在招聘的早期创业公司，用 LLM 读取其网站并提取信息，查找创始人邮箱，随后生成个性化的纯文本冷邮件并保存到 Gmail 草稿箱。工具本身从不发送邮件，Gmail 客户端仅调用 drafts().create，并有测试防止加入发送调用。用户在 profile.json 中一次性描述自己，每封草稿按公司领域匹配其项目；SQLite 做去重与状态跟踪（drafted/sent/replied/bounced 等阶段），并可防止对同一公司重复发信。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多来源抓取招聘中的早期创业公司并用 LLM 提取网站信息
- 创始人邮箱查找支持 Hunter、Apollo、Tomba、Snov、Findymail 等多个可选服务
- 生成的邮件只存入 Gmail 草稿箱，工具自身永远不发送
- SQLite 记录每家公司的跟进阶段，并阻止向已联系过的公司重复发送

## 适用场景

- 投递实习或初级岗位前批量生成针对创业公司的个性化冷邮件
- 跟踪已发送的求职邮件是否有回复、退信或进入面试
- 查找创业公司网站上未公开的创始人联系方式

## 场景标签

`网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L19: A CLI that finds early-stage startups, reads their website with an LLM, finds a founder's email, and
> L29: sources (YC / HN / Product Hunt / funding news / manual) -> scraper -> LLM extractor -> email finder
> L30:         -> email generator -> Gmail draft -> SQLite (dedupe + status)

## 星数曲线

```mermaid
xychart-beta
    title "Poushali-02/seedreach 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-28"]
    y-axis "stars" 14 --> 22
    line [15, 16, 17, 18, 19, 21, 21]
```

2026-11-29 15 → 2026-12-28 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c6e1bc79b6ac` · [字段定义](../../DATASET.md)*
