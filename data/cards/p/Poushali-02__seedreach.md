# Poushali-02/seedreach

⭐ 21 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Poushali-02/seedreach) · [官网](https://seedreach.space) · 个人维护

**帮求职者发现初创公司并起草个性化冷邮件的 CLI**

命令行工具：从 YC、Hacker News、Product Hunt、融资新闻等来源抓取正在招聘的早期初创公司，用 LLM 读取其网站内容，查找创始人邮箱（支持 Apollo、Hunter、Tomba 等多个可选查询服务与地址验证），根据用户在 profile.json 中一次性填写的自我描述生成匹配公司领域的个性化冷邮件草稿，保存到 Gmail Drafts 供用户审阅发送；工具自身不发送任何邮件，并有测试保证不加入 send 调用。附带跟进邮件起草与投递状态追踪（drafted/sent/replied/bounced 等阶段）及 CSV 导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多来源抓取招聘中的初创公司，LLM 提取网站信息并生成个性化邮件草稿
- 邮件只写入 Gmail Drafts，发送权完全保留给用户（有测试防止 send 调用）
- 多个可选邮箱查找/验证服务（Apollo、Hunter、Tomba、Prospeo 等）按序尝试
- SQLite 去重、投递状态追踪与同会话跟进草稿

## 适用场景

- 为初创公司实习或初级岗位搜索批量准备个性化冷邮件
- 在 Gmail 中审阅、编辑并自行发送 AI 起草的求职邮件
- 追踪每家公司投递后的回复与反弹状态并安排跟进

## 场景标签

`AI 写作` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L19: A CLI that finds early-stage startups, reads their website with an LLM, finds a founder's email, and
> L29: sources (YC / HN / Product Hunt / funding news / manual) -> scraper -> LLM extractor -> email finder
> L30:         -> email generator -> Gmail draft -> SQLite (dedupe + status)

## 星数曲线

```mermaid
xychart-beta
    title "Poushali-02/seedreach 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-25"]
    y-axis "stars" 13 --> 22
    line [14, 15, 16, 17, 18, 19, 21, 21]
```

2026-11-26 14 → 2026-12-25 21（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `824b910a1d62` · [字段定义](../../DATASET.md)*
