# Poushali-02/seedreach

⭐ 21 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Poushali-02/seedreach) · [官网](https://seedreach.space) · 个人维护

**为求职者自动生成个性化初创公司冷邮件草稿的 CLI**

命令行工具，从 YC/HN/Product Hunt 等来源抓取招聘中的早期初创公司，用 LLM 读取其网站并提炼业务信息，查找创始人邮箱，基于用户一次性填写的 profile.json（项目按公司领域匹配）生成纯文本冷邮件，保存到 Gmail 草稿箱由用户审阅后手动发送，工具自身从不发送邮件（有测试防止加入 send 调用）。用 SQLite 去重，tracker 可追踪 drafted/sent/replied/bounced 等阶段并阻止重复邮件。要求 Python 3.10+、Gmail 账号与 Google Cloud 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 读取公司网站并按用户项目匹配生成个性化邮件草稿
- 只写 Gmail Drafts，测试保证不会自动发送
- 追踪 drafted/sent/replied/bounced/interview 等阶段并防止重复发送
- 多个可选邮箱查找/验证服务（Hunter、Tomba 等）与 Firecrawl/Tavily 兜底抓取

## 适用场景

- 找实习或初级职位时批量起草针对初创公司的冷邮件
- 跟踪每封冷邮件是否已回复或退信
- 通过 profile.json 按公司领域自动挑选最匹配的项目展示

## 场景标签

`AI 写作` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L19: A CLI that finds early-stage startups, reads their website with an LLM, finds a founder's email, and
> L25: **It never sends email.** The Gmail client only calls `drafts().create`, and a test fails if a `send`
> L29: sources (YC / HN / Product Hunt / funding news / manual) -> scraper -> LLM extractor -> email finder

## 星数曲线

```mermaid
xychart-beta
    title "Poushali-02/seedreach 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-27"]
    y-axis "stars" 14 --> 22
    line [15, 16, 17, 18, 19, 21, 21]
```

2026-11-28 15 → 2026-12-27 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `6771515e9850` · [字段定义](../../DATASET.md)*
