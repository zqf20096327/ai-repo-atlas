# Poushali-02/seedreach

⭐ 21 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Poushali-02/seedreach) · [官网](https://seedreach.space) · 个人维护

**帮求职者的 CLI：找初创、生成个性化冷邮件存入 Gmail 草稿**

一个面向实习/初级岗位求职者的命令行工具：从 YC、Hacker News、Product Hunt、融资新闻等来源抓取正在招聘的早期初创公司，用 LLM 读取其网站并提取信息，查找创始人邮箱（含 Apollo、Hunter 等多个可选查找服务），基于用户 profile.json 生成个性化纯文本冷邮件并写入 Gmail 草稿。核心限制：工具自身永不发送邮件，只调用 drafts().create，且有测试防止加入 send 调用；附带回信跟踪、自动跟进草稿与公司简报生成。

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

- 多来源线索抓取 + LLM 网站提取 + 邮箱查找的流水线，SQLite 去重与状态管理
- 只写 Gmail 草稿不发送，测试保障不加入 send 调用
- 回信跟踪（sent/replied/bounced 等阶段）、每周自动跟进草稿、回复时生成公司简报推送 Telegram/Discord/GitHub issue
- 支持 Gemini（默认）与 Anthropic 双 LLM 后端

## 适用场景

- 找实习或初创公司早期职位时批量准备个性化冷邮件
- 跟踪已发送求职邮件的回复与退信状态
- 收到创始人回复后快速生成面谈准备简报

## 场景标签

`AI 写作` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L19: A CLI that finds early-stage startups, reads their website with an LLM, finds a founder's email, and
> L25: **It never sends email.** The Gmail client only calls `drafts().create`, and a test fails if a `send`
> L29: sources (YC / HN / Product Hunt / funding news / manual) -> scraper -> LLM extractor -> email finder

## 星数曲线

```mermaid
xychart-beta
    title "Poushali-02/seedreach 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-20"]
    y-axis "stars" 12 --> 22
    line [13, 14, 15, 16, 17, 18, 19, 21, 21]
```

2026-11-21 13 → 2026-12-20 21（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `71a5041f77df` · [字段定义](../../DATASET.md)*
