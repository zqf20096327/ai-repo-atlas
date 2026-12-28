# mugar123/papertok

⭐ 147 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mugar123/papertok) · [官网](https://papertok.app) · 个人维护

**面向研究者的个性化论文发现流：刷feed式读论文**

PaperTok 是一个可滚动浏览的个性化科学论文feed应用：用户选择学科与主题后，通过 For you 推荐流、快捷搜索（论文/作者/机构/资助项目）、相似论文与引用图谱发现文献，支持关注、点赞、阅读列表、BibTeX/RIS 导出与 Zotero 对接。在支持全文的论文上可生成三档难度（Beginner/University/Researcher）的 AI 摘要，并对选中文本请求解释；同时提供高亮笔记、周报邮件、大学图书馆访问验证。前端 React+Vite，API 运行于 Cloudflare Worker，认证与用户数据用 Firebase；论文数据来自 arXiv、OpenAlex、PubMed、OpenReview、Hugging Face 等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- For you 个性化推荐流与 Following 关注流，覆盖十四个学科
- 三档阅读级别的 AI 全文改写与选中文本解释（标注为 AI 生成、不替代原文）
- 引用图谱可视化与相似论文推荐，支持 BibTeX/RIS 导出与 Zotero 推送
- 大学邮箱验证后经图书馆路径获取全文

## 适用场景

- 按兴趣刷feed式发现本领域外的相关论文
- 为课程、读书会或论文写作整理公开分享的阅读列表
- 用不同难度级别的 AI 摘要跨领域读懂论文
- 通过 ORCID/关注追踪引用自己或所关注作者的新论文

## 场景标签

`推荐系统` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L81: On the web, **Read article → AI summary** opens an AI adaptation of supported full text when
> L172: PaperTok brings together records from **arXiv, OpenAlex, PubMed, OpenReview, Hugging Face**

## 星数曲线

```mermaid
xychart-beta
    title "mugar123/papertok 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-28"]
    y-axis "stars" 135 --> 149
    line [137, 136, 138, 139, 142, 143, 144, 145, 146, 147, 148, 147]
```

2026-11-29 137 → 2026-12-28 147（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b5f57f80ac1e` · [字段定义](../../DATASET.md)*
